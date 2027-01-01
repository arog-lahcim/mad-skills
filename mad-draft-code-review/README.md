# mad-draft-code-review

Leave unpublished draft review comments on a GitLab MR or GitHub PR, then stop
so the user can edit them in the UI.

Agent instructions live in [`SKILL.md`](SKILL.md). This README documents the
review flow for humans (and for packaging/upload context). Keep workflows
**generic** — no org/project hard-coding (see Mad Skills `AGENTS.md`).

## Name and trigger

| Field | Value |
|-------|--------|
| **name** | `mad-draft-code-review` |
| **description** | Leave unpublished draft code-review comments on GitLab MRs or GitHub PRs. Use when the user asks to review a merge request or pull request, open a draft review, add review comments without publishing, refine pending draft notes, or apply edits / decisions left under existing drafts. |
| **Invocation** | Attach the skill or ask to draft-review an MR/PR |

## Review realization

The only `AskQuestion` in this path is the pre-post budget gate. After drafts
exist, the agent finishes the written reply and stops; the user reviews in the
MR/PR UI.

Anything the review considered and then dropped is also one unpublished
general comment: a bullet list, lead line "Not blocking. Considered these and
left them out of the inline notes:". The chat summary repeats that list; it
does not replace the comment. Skip the comment only when nothing was dropped.

The review checks correctness, edge cases, tests and acceptance criteria on
every change. It then checks only the risks the diff touches: repeated or
out-of-order processing, concurrency, stored data and migrations, contracts,
performance, error handling, access and secrets, and production diagnosis. The
list is in `SKILL.md`, "What to look for". An observation becomes a candidate
finding only when it can really happen, no other layer prevents it, it is not a
deliberate convention, and its impact is realistic.

```mermaid
flowchart TD
  startNode[User asks for draft review]
  loadCtx[Load MR or PR context]
  renameChat[Rename chat]
  ticket[Load ticket and referenced specs]
  checkout[Checkout branch and read changed files]
  review[Review: always-checks plus risks the diff touches]
  realCheck[Drop what cannot happen or is already prevented]
  cut[Cut by ownership, confidence, budget]
  budget{Over finding budget?}
  askKeep[AskQuestion: which findings to keep]
  postDrafts[Post unpublished drafts]
  required{Any finding-weight drafts?}
  needsWork[Needs-work signal if prior ready]
  readySignal[Ready-to-merge reactions]
  fullReply[Full chat summary, cut list, steering]
  stopNode[Stop: no closer, no wait]
  uiReview[User reviews drafts in MR UI]
  later[Later typed: apply, re-review, or publish]

  startNode --> loadCtx --> renameChat --> ticket --> checkout --> review --> realCheck --> cut --> budget
  budget -->|yes| askKeep --> postDrafts
  budget -->|no| postDrafts
  postDrafts --> required
  required -->|yes| needsWork --> fullReply
  required -->|no| readySignal --> fullReply
  fullReply --> stopNode --> uiReview
  uiReview -.-> later
  later -.->|apply or re-review| review
```

Removed from this path: the post-pass four-option `AskQuestion` (`Apply my draft
edits now`, `Re-review`, `Publish`, `Nothing for now`). That node used to sit
between the full reply and stop and cut the chat summary short.

Later typed commands still work (`apply draft feedback`, re-review, publish).
The agent never publishes unless the user later asks.

## Out of scope

- Auto-publish, approve, request changes, or merge
- Process maps in `SKILL.md` (agent instructions only; this README is the human doc)
