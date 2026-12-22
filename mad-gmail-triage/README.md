# mad-gmail-triage

Triage a Gmail inbox into three labels so the human can finish quickly: what to
delete (`bin`), what to keep as a record (`archive`), and what only the human can
decide (`undecided`). The agent changes labels only; deleting and archiving stay
with the human.

## Contract

- One label from the scheme per message; a move adds the new label and removes
  the old one in a single call.
- Unclear cases go to `undecided`; the human clears them in batches.
- A protected sender is never labeled, not even as a proposal.
- `archive` means "still to be archived by the human", so it is only meaningful
  until the message leaves INBOX.

## Profile (required)

The account-specific part lives in a private Markdown file the skill reads before
the first batch - by default `~/.config/gmail-triage/profile.md`, or a path the
user names. It is never stored in this repository.

| Heading | Content |
|---------|---------|
| `## Labels` | Table: role, label name, optional current ID |
| `## Reply style` | Reply language and tone, report shape |
| `## Protected senders` | Never labeled, never proposed for deletion |
| `## Always archive` | Addresses, domains and topics that are archive before any bin rule |
| `## Exceptions to the default rules` | Account deviations, each with the reason |
| `## Not confirmed` | Proposals the user has not approved |
| `## Decisions already taken` | Rulings from earlier runs that overrule the defaults |
| `## Scope notes` | Mailbox size, first year to scan, earlier cleanups |

Label names are the source of truth. IDs are resolved by name at runtime, because
a recreated label gets a new one.

The full schema, the skeleton to copy, and the flow for creating a profile when
none exists are in [SKILL.md](SKILL.md#profile).

## Install

Part of Mad Skills; see the repository [README](../README.md) and
[INSTALL.md](../INSTALL.md). Requires a Gmail connector that supports query
search with pagination, label listing, batch label changes and reading a
message's labels.
