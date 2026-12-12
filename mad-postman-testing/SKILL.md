---
name: mad-postman-testing
description: >-
  Use when testing an API with the Postman CLI or a saved Postman collection,
  when a GraphQL call is stored as HTTP POST, or when the CLI reports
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
path that stores and runs a GraphQL request.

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
  - type: afterResponse
    language: text/javascript
    code: |
      pm.test("ok", function () {
          pm.response.to.have.status(200);
      });
```

`variables` is a YAML string of JSON. `credentials` is a map, the shape
`workspace pull` writes. An HTTP script `beforeRequest` becomes `beforeQuery`.

A saved example is `$kind: graphql-example`. Each `response.events[]` entry
needs `id` or lint reports FMT016. `postman workspace lint` takes no `--json`.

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
empty. Push creates a v3 collection. Confirm with `postman collection get`
that the item `$kind` is `graphql-request`.

Pushing a mapped collection after its request files were removed removes
those cloud requests. Create and confirm the GraphQL collection first. Then
delete the old HTTP requests with `postman collection request rm`.

Do not put a live access token in an environment that gets pushed.

## Run

`postman collection run <collection> -e <environment>`. Pass a short-lived
token only for that run. Do not print it.

## Traps

| Move | What happens |
| --- | --- |
| `--type graphql` on an HTTP request | Create: `Item type 'graphql-request' is not supported`. Update: `Sync-proxy PATCH for graphql-request is not yet supported`. |
| `--variables` on an HTTP request | `--variables is only valid for a graphql request.` |
| Public API with the CLI token | 401 or 403. Stop. |
| `workspace lint --json` | Unknown option on 1.98. |
| Computer Use on Postman.app | Needs Screen Recording and Accessibility. Stop when those are denied. |
