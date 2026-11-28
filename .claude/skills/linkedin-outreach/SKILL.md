---
name: linkedin-outreach
description: Send approved LinkedIn messages, InMails and connection notes through Claude in Chrome, check InMail cost first, and verify each send. Use only after Robin approved the exact texts and recipients. Covers composer quirks, shadow-DOM dialogs and verification.
---

# LinkedIn outreach

Only send texts Robin approved, to the recipients he approved, in this batch.

## Message or InMail

1. Open the profile. Find the `Message` link in `main`; clicking may do nothing, so navigate to its `href` (`/messaging/compose/...`).
2. Wait ~5 s, then read the line under the recipient:
   - `Free message` → no cost.
   - `Use 1 of N InMail credits` → costs 1. If no credits or an upgrade prompt, stop and report.
3. Click the Subject field, type the subject. Click the body, type paragraph by paragraph with `shift+Enter` for line breaks (plain Enter may send).
4. Read back subject and body (start and end) before sending.
5. Click Send once. Verify: URL becomes `/messaging/thread/...` and the page contains the recipient name and a phrase from the text. Never resend if unsure; report instead.

## Connection request with a note

The connect dialog renders in a shadow DOM. Use this flow in `javascript_tool`:

```js
const sr = () => [document, ...[...document.querySelectorAll('*')].filter(e => e.shadowRoot).map(e => e.shadowRoot)];
const btn = t => sr().flatMap(r => [...r.querySelectorAll('button')]).find(e => e.innerText.trim() === t);
// Open: aria-label "Invite <First name> ... to connect" in main, else under the "More" button.
// Then poll up to 8 s for btn('Add a note'), click it, poll for the textarea, focus it.
```

Type the note with the `computer` type action (max 300 characters). Check the textarea value starts and ends as expected, then click `btn('Send')`.

Verify on the profile (reload; open "More" if needed): an aria-label starting with `Pending, click to withdraw invitation`.

## After each batch

- Close the tabs you opened.
- Report a table: name, channel, time, cost, verified.
- Append to `data/outreach-log.csv`.

## Gotchas

- Output containing URLs with query strings may be hidden by the extension (`[BLOCKED: ...]`); strip URLs before returning text.
- Viewport size changes between pages; re-take a screenshot before coordinate clicks.
- Search result lists lazy-load; scroll the last item into view to load more.
