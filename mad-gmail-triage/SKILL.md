---
name: mad-gmail-triage
description: >-
  Triage a Gmail inbox into a three-way label scheme (bin, archive, undecided)
  with the human in the loop: the agent only labels, the human deletes and
  archives. Use when the user asks to clean up an inbox, label new or unseen
  mail, re-review an archive queue, reassign labels after manual edits, or
  repeat an earlier inbox triage run.
---

# Gmail inbox triage

Sort mail into three buckets so the human can finish the job quickly: what to
delete, what to keep as a record, and what only the human can decide. The agent
never deletes, never archives, and never touches a sender the user protects.

Everything concrete - label names, protected senders, always-archive senders,
reply language - comes from the user's private profile. This file is generic: do
not invent those values and do not write them here.

## Contract

1. **Labels only.** The agent changes labels. Deleting, archiving (removing
   INBOX), unsubscribing and reporting spam stay with the human, even when the
   connector would allow them.
2. **One label from the scheme per message.** Moving a message is a single call
   that adds the new label and removes the old one.
3. **When unsure, use undecided.** A wrong delete costs more than a question, and
   the human clears undecided in batches.
4. **The archive label means "still to be archived by the human".** It only makes
   sense on a message that is still in INBOX. Gmail keeps labels when a message
   is archived, so after the human archives a batch, run the post-archive
   cleanup instead of stacking labels on mail that already left INBOX.
5. **Never label a protected sender**, not even as a proposal to delete.

Other labels on the account are left alone. A starred or important message may
still end up in bin if the rules say so, but mention the star in the report.

## Profile

The profile is the account-specific half of this skill: label names, protected
senders, always-archive senders and subjects, reply style, and exceptions to the
default rules below. It is a single Markdown file, kept by the user outside this
repository - `~/.config/gmail-triage/profile.md` by default, a path the user
names, or a rule named for Gmail triage. Read it before the first batch. Never
write personal values into this skill.

### Schema

Use these headings in this order. Only `Labels` is required; drop a section the
user has nothing for.

| Heading | Content |
|---------|---------|
| `# Gmail triage profile` | Title and one line naming the skill that reads the file |
| `## Labels` | Table: role (`bin`, `archive`, `undecided`), label name, optional current ID |
| `## Reply style` | Reply language and tone; the shape of a batch report |
| `## Protected senders` | One address per line with the reason in parentheses; never labeled, never proposed for deletion |
| `## Always archive` | Addresses, whole domains and topics that are archive before any bin rule |
| `## Exceptions to the default rules` | Where this account deviates, each with the decision and the reason |
| `## Not confirmed` | Proposals the user has not approved; talk about them, do not act |
| `## Decisions already taken` | Rulings from earlier runs that overrule the defaults, with the reason |
| `## Scope notes` | Mailbox size, first year to scan, earlier cleanups, companion projects |

Rules for the content:

- label names are the source of truth; an ID in the table is a hint only;
- write addresses, domains and subject fragments exactly as they appear, one per
  line or bullet, so the agent can match them with a `from:` or subject search;
- record every decision with its reason, so a similar case can be extended
  instead of guessed;
- anything unapproved belongs under `Not confirmed`, and gets no label change
  without a fresh instruction;
- no message IDs and no per-run state that Gmail already holds (which label a
  message carries is the mailbox, not the file).

### Skeleton

Fill this in, drop what does not apply, and keep the headings as written.

```markdown
# Gmail triage profile

Read before the first batch by the `mad-gmail-triage` skill.

## Labels

| Role | Label name | Current ID (reference only) |
|------|------------|-----------------------------|
| bin | `agent/bin` | |
| archive | `agent/archive` | |
| undecided | `agent/undecided` | |

## Reply style

<language, tone, report shape>

## Protected senders

- `someone@example.com` (reason)

## Always archive

- family and friends: `relative@example.com`, `friend@example.com`
- domain `example.edu`
- topics: invoices, booking cancellations, authorities with a case number

## Exceptions to the default rules

- provider "your invoice is available" -> archive without an attachment (reason)

## Not confirmed

- notices from `shop.example` about an available document

## Decisions already taken

- duplicate order confirmations: keep the one with the invoice (reason)

## Scope notes

- mailbox of about N messages; scan from <year>
```

### When there is no profile

Ask once, in one message, for the minimum: label names, protected senders,
senders or domains that are always archive, reply language and tone, and any
account exceptions. Create the file with the skeleton filled in at
`~/.config/gmail-triage/profile.md`, show it, and use it for the session. Ask
where the file should live before writing it if the user keeps config elsewhere.
Never put personal addresses into this skill or into a public repository.

Resolve label IDs from names at runtime (list labels, match by name). Never
hard-code an ID: a recreated label gets a new one, and a stale ID means labels
land nowhere while the run looks successful.

Required capabilities: Gmail query search with pagination, listing labels, batch
label changes, reading labels of a message. Use whichever connector is installed
(Gmail API, an MCP server) and adapt the query syntax to it.

## 1. Scan INBOX

Fetch every message that is in INBOX and carries no label from the scheme, month
by month using `after:` and `before:`, paginating to the end. A search on the
label alone returns only the first page (roughly 100 results), so the monthly
window is not optional.

Respect the connector's rate limits:

- keep at most 3 searches in flight and pause between them (about 1.5 s; on error
  back off 3 s, 6 s, 9 s). More parallelism produces "client already waited"
  errors and false "message not found" results;
- a message missing from a scan does not prove it changed. Re-check it by
  `from:` and date before concluding it was deleted or archived;
- variables do not survive between separate shell or tool calls. Persist state to
  JSON files in the working directory: id, from, subject, date, labels, snippet,
  attachments. Verification, diffing and reporting all read those files.

Done when, for every month in range, the fetched count matches a second count and
a search for `in:inbox -label:<bin> -label:<archive> -label:<undecided>` returns
zero for that month.

## 2. Classify

Walk this ladder for every message and stop at the first match:

1. Protected sender -> skip, no label.
2. Archive rule -> archive label.
3. Bin rule -> bin label.
4. No confident match -> undecided.

An archive rule beats a bin rule. Example: automated payment notices from a
company go to bin, while a message written by a person at that company goes to
archive.

## 3. Pairs and duplicates

Every order, booking and payment keeps exactly one message: the one with the most
detail - item list, amounts, attached invoice or PDF. The rest go to bin.

For each order number that appears in several messages, name the winner and check
that the winner is not in trash. If the winner was deleted and a loser was not,
the loser becomes the winner and goes to archive. An order with a single message
stays in archive even without an invoice: it is the only trace of the purchase.

## 4. Verify before applying

For every batch, check each message live (search by `from:` and date):

- still in INBOX;
- no other label from the scheme, unless the move is deliberate;
- not in trash;
- for a delete, a better twin exists and is not in trash;
- no protected sender and no always-archive sender in the batch.

Done when every ID in the batch has an OK in the verification file. An ID without
OK drops out of the batch and is reported as skipped, with the reason.

## 5. Apply

Use batch label changes (up to 1000 IDs per call): add the new label, remove the
old one. Re-read the labels after a short pause and confirm that each message
carries exactly one label from the scheme.

## 6. Report and iterate

After each batch tell the user: how many messages, which groups with examples,
which IDs were skipped and why, and what remains undecided. The user reviews in
Gmail, archives or deletes by hand, and asks for the next batch.

When the user says they changed things manually ("I fixed a few, check and
reassign"):

1. Diff the live mailbox against the saved snapshot file.
2. List what they archived, deleted and moved between labels.
3. Name the pattern behind each move ("document available, log in and download"
   -> bin; event details and photos from a coach -> archive).
4. Apply the pattern to similar messages, but propose the uncertain ones instead
   of moving them.
5. Save durable rules to the user's profile or memory, not to this file.

When the user asks to point rather than move ("just show me what to delete"), do
not change any label. Show two lists - certain and to decide - wait for approval,
and move only what was approved.

## 7. Final archive review

When only the archive label remains, review all of it grouped by sender (subject,
date, attachment present). Look for mail that the rules, or the user's recent
manual moves, place in bin. Verify every ID live and show two lists: certain to
delete, and to decide.

## 8. Post-archive cleanup

Once the user archived everything that carried the archive label:

1. Collect the archive-labeled messages month by month with pagination, oldest to
   current, and save IDs with labels to a file.
2. Confirm none of them is still in INBOX. A message still in INBOX keeps the
   label until the user acts on it.
3. Remove the label in batches (up to 1000 IDs, add nothing).
4. Confirm that a search for each label returns zero.

Done when searches for all three labels return zero, no message carries two labels
from the scheme, and no protected sender carries any of them.

Mail outside INBOX (previously archived, sent, written to another account) is not
part of an `in:inbox` scan. When the user reports a "missed message", check it by
`from:` and date. Without INBOX there is nothing to archive, so it needs no label.

## Default rules

Overridden by the profile when it says otherwise.

### Archive: keep as a record

- **People.** Mail written by a human to the user: family, friends, neighbours,
  accountants, contractors, people at companies. Classify by sender before
  classifying by subject.
- **Documents and money.** Invoices, receipts, payment and transfer confirmations,
  statements and reports with an attachment, tax reports.
- **Orders.** Order confirmations with item details - the user's purchase history.
  One message per order, preferably the one with the invoice.
- **Bookings.** Reservation confirmations and cancellation confirmations, because
  a cancellation is the proof that it was cancelled.
- **Policies.** Actually issued policies and claim documents as PDF, not offers
  and not renewal ads.
- **Travel.** Boarding passes, tickets, e-tickets, vouchers, hotel and flight
  confirmations, arrival cards and entry declarations, correspondence with hosts
  and rental companies that contains arrangements, event details from a trip.
- **Authorities and cases.** Tax office, insurer, municipality, court, police,
  health service, university and bank mail with a case number or a decision,
  fines and reports of an offence.
- **Work.** Recruiter conversations the user answered, interview invitations,
  contracts, offers, employment documents.
- **Events.** Details, photos and personal newsletters of an event or coach the
  user took part in.

### Bin: no lasting value

- Marketing, newsletters, promotions, discounts and renewal offers.
- "Your document is available, log in and download" with no file attached. The
  profile may exempt providers the user keeps.
- Order and shipping status: "shipped", "out for delivery", "status changed",
  tracking notices, "we received your order" when a confirmation exists.
- Surveys, review requests, feedback, ratings.
- Accounts and onboarding: sign-ups, invitations, welcome mail, account notices.
- One-time codes, login alerts, password resets, payment reminders without a
  document.
- Terms, privacy policy and data processing updates.
- Travel reminders: check-in nudges, "confirm your flights", door codes when the
  booking confirmation is a separate message.
- Auto-replies and automatic acknowledgements, including "thank you for applying"
  and cold recruiter offers the user never answered.
- Intermediate payment and refund stages when a final confirmation exists. The
  confirmation that money moved stays in archive.
- Duplicates of an order already kept (see Pairs and duplicates).
- A message posing as an invoice from a private address with an attachment: label
  bin and tell the user not to open the attachment.

### Undecided: the human decides

- A seller that may hold the only proof of purchase.
- A human in an unclear role.
- A code that may still be needed.
- Several similar messages with no obvious winner.

After the user decides, remove undecided and add the right label. When the user
deletes or archives an undecided message themselves, the label goes away with it.

## Failure modes seen in practice

Check these on every batch:

1. **Confirmations in bin.** Order confirmations are purchase history, so they
   belong in archive. Only shipping and status notices go to bin.
2. **Two messages per order.** Keep one, preferably with the invoice or item list.
3. **Cancellations in bin.** A cancellation confirmation proves the cancellation
   happened, so it is archive.
4. **Family and friends in bin.** Sender first, subject second.
5. **Travel documents in bin.** Arrival cards and entry declarations are travel
   documents.
6. **Surveys and review requests missed.** Search each batch for "survey",
   "review", "rating", "feedback", "opinia", "ocena".
7. **Policies versus ads.** A real policy PDF and a premium payment confirmation
   are archive; a renewal offer is bin. When you see a renewal offer, check
   whether the real policy for that year exists.
8. **Labeling while the user is tidying.** Reading labels earlier and applying
   later labels mail the user has just archived. Re-read labels and INBOX right
   before every batch.
9. **User deletions as signal.** When the user deletes what the agent marked as
   archive, the pattern was bin: document-available notices, "we assigned a
   handler to your case", "order received".
10. **User archive moves as boundary.** Mail the user moved from bin to archive
    shows where the line is: event details, receipts for a digital purchase,
    boarding passes, shop invoices.

## Retention

- Archive: the user removes INBOX and keeps the label as history.
- Bin: the user deletes it; Gmail purges trash after 30 days.

An automated TTL script (age-based deletion, dry run first) is a separate project
and out of scope here.

## Session checklist

- Searches for bin, archive and undecided return zero once the run is finished
  and cleanup is done.
- No message carries two labels from the scheme.
- No protected sender carries any label from the scheme.
- New rules from the session are saved to the profile or memory, not to this file.
