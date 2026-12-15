# mad-postman-testing

Agent instructions live in [`SKILL.md`](SKILL.md).

![Request, approval, grant](diagrams/request-approval-grant.png)

*A grant exists only while both its request and its approval exist. security-controller is the only component that writes the grant.*

![PT-01: Save a GraphQL request for the Postman GUI](diagrams/PT-01.png)

*The agent writes a graphql-request and, when a body exists, a graphql-example, then pushes both. The GUI reads that cloud copy later.*

1. Use Postman CLI 1.98 or newer and a logged-in `postman whoami`.
2. `workspace pull` into a directory that is not a git checkout.
3. Write the call as `graphql-request`. When it needs a credential the selected environment does not hold as a current value, include the workspace's existing `beforeQuery` and put those keys on that environment. Put each test in `afterResponse`.
4. When the cloud collection is HTTP only, move the request to a new folder and leave its cloud id empty.
5. `workspace lint`, then `workspace push --yes`.
6. When a response body exists, write a `graphql-example` (`response.events[]` needs `id`).
7. Push that example.
8. `collection get` shows `graphql-request`, `beforeQuery` when the call needs a login, the `afterResponse` test, and `graphql-example`.

The Postman GUI reads that cloud copy. The skill does not open the app. `postman collection run` prints to the terminal, so a body from that run still has to be written into the example and pushed.

Sources for the pictures: [`diagrams/`](diagrams/).
