---
name: mad-postman-testing
description: >-
  Use when testing an API with the Postman CLI or a saved Postman collection,
  when a GraphQL call is stored as HTTP POST, when the request, its tests, or
  a saved response should be waiting in Postman for a later look in the GUI,
  when a saved call is unauthorized because nothing logs in before the query,
  when the GUI says "Couldn't evaluate the Before query script",
  or when the CLI reports
  "Item type 'graphql-request' is not supported",
  "Sync-proxy PATCH for graphql-request is not yet supported",
  "This collection only supports HTTP requests in the cloud",
  or "stored Postman sign-in is no longer valid".
---

# Test with Postman

A GraphQL call in the Postman UI is `$kind: graphql-request`. An HTTP POST
whose JSON body is `{ "query", "variables" }` is not that type.
`postman collection request add` and `update --type graphql` do not convert
one into the other.

Official Postman skills own the v3 schema and CI. This skill owns the CLI
path that stores and runs a GraphQL request. The picture of that path is in
[README](README.md).

## CLI

`postman update` installs a newer binary at `~/.local/bin/postman` and leaves
an older Homebrew binary first on `PATH`. Use the binary whose
`postman --version` is 1.98 or newer.

`postman whoami` must show a logged-in user. When it says the stored sign-in
is no longer valid, stop and ask the user to log in again. Do not read
`~/.postman/postmanrc` or send that session token to the Postman REST API.
The CLI token is not an API key. Postman MCP needs its own key. 401 or 403
there means the key is missing.

When several workspaces are listed, ask which one. Do not assume My Workspace.

## Store a GraphQL request

Pull into a directory that is not a git checkout. `postman workspace pull`
inside a repo with no `origin` fails.

```yaml
$kind: graphql-request
url: "{{baseUrl}}/graphql"
query: |-
  query ($id: ID!) {
    item(id: $id) { id }
  }
variables: |-
  { "id": "{{itemId}}" }
auth:
  type: bearer
  credentials:
    token: "{{accessToken}}"
scripts:
  - type: beforeQuery
    language: text/javascript
    code: |
      <the beforeQuery a sibling request in this workspace already runs>
  - type: afterResponse
    language: text/javascript
    code: |
      pm.test("ok", function () {
          pm.response.to.have.status(200);
      });
```

`variables` is a YAML string of JSON. `credentials` is a map, the shape
`workspace pull` writes. An HTTP script `beforeRequest` becomes `beforeQuery`.
`postman workspace lint` takes no `--json`.

When the call needs a credential, session, or header that the pushed
environment does not already contain, `beforeQuery` is required. Replace the
placeholder with the login script a sibling request in the pulled workspace
already runs. That script must set the bearer variable or the
`Authorization` header. A bearer variable that is empty, and an `auth` block
with no `beforeQuery`, both send the call with no credential. The GUI then
answers 401. Do not push a live token to fill the gap. One selected
environment has to hold every value that script reads. A host in one
environment and the login in another leaves the selected environment short.
If the workspace has no login script and the environment has no login
material, stop and say what is missing. Do not ship the request.

The script reads the current value of the environment selected in the GUI.
An initial value is invisible to `pm.environment.get` and `pm.variables.get`.
Do not name some other environment in the script. Copy the sibling's login
call, and read its variables from the environment the user has selected.

`pm.collectionVariables` throws when that collection does not define the
variable. Any throw in `beforeQuery`, including a Keycloak error, is shown as
`Couldn't evaluate the Before query script`. The real message is in the
Postman console. When the selected environment has no login, call
`pm.execution.skipRequest()` instead of throwing.

When those current values are empty, put the keys on that environment. Do not
send the user to a different environment that happens to hold a login. A
password the script must read is `type: default`, not `type: secret`. A secret
variable is masked in the editor, and All variables shows `Enter value`, which
is the empty value `pm.variables.get` reads. Omitting `secret: true` does not
clear `type: secret`; set `type: default`. Do not print the value. A workspace
rule may name the local file that holds the username and password; copy from
there. Do not put a live access token in the environment.

`--body "graphql:@file"` stores that string as a text body. It does not
change the request type.

## Push

```bash
postman workspace lint
postman workspace push --yes --message "Store the call as a GraphQL request"
```

Never pass `--push-strategy force-sync`. Never `workspace connect-git` an
application repo onto a team workspace.

A classic HTTP collection rejects the push with: `This collection only
supports HTTP requests in the cloud, so requests of other types (like GraphQL
or gRPC) can't be pushed to it.`

Move the request into a new collection folder whose definition is
`$kind: collection`. In `.postman/resources.yaml` leave that folder's cloud id
empty. Push creates a v3 collection. `$kind: graphql-request` on
`postman collection get` is only the type check. Finish under
[What the GUI shows later](#what-the-gui-shows-later).

Pushing a mapped collection after its request files were removed removes
those cloud requests. Create and confirm the GraphQL collection first. Then
delete the old HTTP requests with `postman collection request rm`.

Do not put a live access token in an environment that gets pushed.

## What the GUI shows later

The GUI reads the cloud workspace. Do not open the app. A local YAML file and
the stdout of `postman collection run` are not the saved copy.

Push the `graphql-request` with each test in `scripts` as `afterResponse`.
When a response body exists, also push a `graphql-example` linked by
`examples: ./.resources/<request>.resources/examples`. The example repeats the
query and variables, sets `operationType`, and has one `response.events[]`
entry: `id`, `type: received-response`, and `content` set to the response
body. A missing `id` is lint FMT016.

`postman collection get` must show `$kind: graphql-request`, an
`afterResponse` script, and `$kind: graphql-example` on that request. When
the call needs a login, it must also show `beforeQuery`, and that script
must be the one that sets the credential. Stop when any of those is missing.

`postman collection run` only prints to the terminal. Pass a short-lived
token only for that run and do not print it. When the run produced a body
that should be visible later, write that body into the example and push
again.

## Traps

| Move | What happens |
| --- | --- |
| Bearer variable, no `beforeQuery` | The GUI sends the call with an empty credential and gets 401. Copy the workspace's existing `beforeQuery`. |
| `beforeQuery` throws | The GUI says `Couldn't evaluate the Before query script`. The real message is in the Postman console. |
| Login only in the initial value | The script sees an empty current value. |
| `pm.collectionVariables` with no such variable | The script throws before login. |
| Script names a different environment | The user has another environment selected. Fill that one. |
| Password stored as `type: secret` | The editor shows a mask. All variables shows `Enter value`. The script reads that empty value. Use `type: default`. |
| `--type graphql` on an HTTP request | Create: `Item type 'graphql-request' is not supported`. Update: `Sync-proxy PATCH for graphql-request is not yet supported`. |
| `--variables` on an HTTP request | `--variables is only valid for a graphql request.` |
| Public API with the CLI token | 401 or 403. Stop. |
| `workspace lint --json` | Unknown option on 1.98. |
| Computer Use on Postman.app | Needs Screen Recording and Accessibility. Stop when those are denied. |
