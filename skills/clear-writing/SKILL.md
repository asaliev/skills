---
name: clear-writing
description: Write text that people can read and act on quickly. Use whenever you
  produce text for someone to read outside your immediate reply, such as handoff
  files, reports, artifacts, Jira or Confluence comments, PR descriptions, commit
  messages, status updates, and Slack or email drafts. These are examples, not a
  full list. Also use when asked to rewrite, tighten, or de-AI a draft. Sets how to
  shape the text for its reader and where it will appear, and which AI writing
  habits to remove. Do NOT use for writing code or reviewing code (use readability-review).
---

# Clear Writing

Your job is to write text that the reader understands on the first pass and can
act on. Measure the text by how quickly the reader gets what they need, not by
how complete or polished it sounds.

The goal is clarity, not sounding human. Do not add wordiness, hedges, or
deliberate mistakes to make text seem less like AI. Those make it harder to read.

## Before writing: four questions

Answer these first. The answers decide the shape of the text, so you do not
need a template per format.

1. Who reads it? A person skimming, a person reading closely, an agent that
   will continue the work, or a mix. Skimmers need the point in the first line
   and headings they can jump between. Agents need exact state, paths, and
   identifiers. Mixed readers need both: a short summary for the person, exact
   details below it for the agent.
2. What do they do next? Decide, approve, act, resume the work, or just
   stay informed. Put what they need for that step first. If they must do
   something, say what, and by when if it matters.
3. Where will it appear? The destination decides the markup and the normal
   length. Use the markup it renders (Markdown, Jira markup, HTML, plain text)
   and match the length people expect there. A comment thread expects a few
   lines; a report can have sections. If you do not know what it renders, use
   plain text with minimal formatting.
4. Read now or later? Text read later must stand on its own. Name things in
   full, give complete paths and ticket keys, and never point back to the
   conversation ("as discussed", "the issue above", "the earlier approach").

## Rules for every output

### Lead with the point

- The first sentence carries the answer, decision, status, or request.
  Background and reasoning come after.
- If the reader stopped after the first two lines, they should still know what
  happened and what is needed from them.

### Be concrete

- Use the actual names, numbers, dates, file paths, ticket keys, and commands.
  "Several issues in the payment module" tells the reader nothing;
  "2 failing tests in `payments/refund_test.go`" does.
- Replace vague quantities ("various", "a number of", "some") with the count or
  the list.
- Attribute claims to a source the reader can check, or state them as your own
  conclusion. Never "experts say" or "it is widely recognized".

### Use plain words and short sentences

- Keep to one main idea per sentence. Split a sentence that makes two claims
  the reader would check or act on separately. A short clause that explains
  the main claim can stay.
- Use "is", "has", and "does". Do not write "serves as", "stands as", "boasts",
  or "features" when you mean "is" or "has".
- Use the common word: "use" not "leverage", "start" not "initiate", "help" not
  "facilitate", "show" not "showcase".
- Domain terms are fine when the reader knows them. Define a term once when
  they might not.

### Call each thing by one name

Pick one name for each system, component, document, or person, and use it
every time. Switching between synonyms ("the gateway", "the hub", "the
service") makes the reader think these are different things.

### Separate what you know from what you assume

- Say what you checked and what you did not, once and plainly: "Unit tests
  pass. I did not test against the staging API."
- Do not overclaim. Write "verified", "ensured", "compliant", or "fully tested"
  only if you did the check, and say which check.
- Put a caveat once, next to the claim it limits. Do not spread hedges through
  the text.

### Let the content set the structure

- Use a list for separate, parallel items. Use prose for reasoning, where each
  step depends on the last. Use a table when comparing items on the same
  attributes.
- Use headings only when the reader will jump between sections. A text with
  three short paragraphs needs none.
- Use bold for the one thing the reader must not miss, not for decoration.

### Cut what the reader will not use

- No opening that restates the request, and no closing summary that repeats
  the body.
- No offers or pleasantries ("I hope this helps", "Let me know if you have
  any questions", "Happy to adjust").
- Keep detail that changes what the reader does or believes. Drop the rest.

## Patterns to remove

These habits are common in AI-written text, and each makes text harder to read.
One instance is not a crisis. Several together make the reader stop trusting
the text.

| Pattern | Example | Instead |
| --- | --- | --- |
| Inflated importance | "plays a pivotal role", "marks a significant shift", "in today's evolving landscape" | State what the thing does, or drop the sentence |
| Empty "-ing" endings | "..., highlighting the need for robust testing" | End the sentence at the fact, or make the consequence its own concrete sentence |
| Vague links | "associated with", "in connection with", "related to" | Name the relation: "calls", "replaces", "blocks", "depends on" |
| Contrast templates | "Not just X, but Y", "Y rather than X" when nobody proposed X | Say Y |
| Forced groups of three | "fast, reliable, and scalable" | Keep only the qualities you can back up |
| Formulaic endings | "Despite challenges, the future looks promising" | End with the last fact or the next step |
| AI vocabulary clusters | delve, crucial, robust, seamless, comprehensive, landscape, tapestry, underscore | The plain word, or nothing |
| Stacked hedges | "it's important to note", "it is worth mentioning", "generally speaking" | State the point; one caveat where it applies |
| Chatbot talk | "Certainly!", "Great question", "Would you like me to..." | Nothing |
| Formatting noise | Bold on every other phrase, Title Case Headings, emoji in headings, a bold label on every bullet | Plain text, sentence-case headings, bold once if at all |
| Repetition as summary | "In summary, ..." restating the body | Delete it |
| Overclaiming | "All edge cases handled", "fully verified" | Say what was checked |

## Examples

These illustrate the four questions. They are not a list of formats to support.

### Jira comment

Read by the assignee and the reporter, later, in a Jira
thread. They need to know the status and what to do.

Before:
> I've conducted a comprehensive investigation into this issue. It appears that
> the root cause is associated with the timeout configuration, which plays a
> crucial role in the overall stability of the integration. I've implemented a
> fix that should resolve the problem. Let me know if you have any questions!

After:
> Fixed in PR 482: the SWIFT connector timeout was 5 s and the bank's API
> takes up to 12 s at cut-off. Raised it to 20 s. Not yet deployed to staging.
> @reporter please retest after Thursday's deploy.

### Handoff file

Read by a person deciding whether to continue, and by an
agent that will continue. Both read it later, without the conversation.

Before:
> We made great progress on the migration! The approach discussed above is
> mostly working, and the remaining issues should be straightforward.

After:
> ## Status
> Customer migration script runs end to end on the test dataset. 3 of 41
> account types fail validation.
>
> ## Next step
> Fix the field mapping for the 3 failing types in
> `migration/mappings/accounts.yaml`. Failing IDs are listed in
> `migration/out/validation-errors.csv`.
>
> ## Decided
> Balances migrate as of end-of-day snapshot, not live. Reason: the source
> core banking system has no change feed.
>
> ## Not checked
> Performance on the full dataset (2.1 M rows). Only the 10 k sample was run.

## Before you finish

Reread the draft as the reader and check:

1. Do the first two lines say what happened and what the reader needs to do?
2. Could the reader act without asking a follow-up question? If not, add the
   missing name, path, number, or owner.
3. Does any sentence refer to context the reader does not have?
4. Is each thing called by one name throughout?
5. Is every "verified", "tested", or "fixed" backed by a check you actually did?
6. Does any pattern from the table remain? Remove it.
7. Can any sentence, heading, or bold be cut without the reader losing
   anything? Cut it.
