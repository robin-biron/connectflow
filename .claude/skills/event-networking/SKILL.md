---
name: event-networking
description: Prepare networking for an event (LinkedIn event page or registrant list). Collect attendees, cross-match anonymised registrant files, rank who to meet for a role or mission in Romandy, and draft outreach in Robin's voice. Use when Robin shares an event link, an attendee list or asks who to contact at an event. Does not send anything by itself.
---

# Event networking

## 1. Collect attendees

- From a LinkedIn event URL, open the attendee search:
  `https://www.linkedin.com/search/results/people/?eventAttending=["<EVENT_ID>"]&page=N`
  Read every page with `get_page_text` (about 10 people per page). Keep name, headline, location, degree and mutual connections.
- From a registrant file (xlsx/csv in `data/`): parse it locally with the Python standard library (zip + XML for xlsx). Note the columns and the size buckets.
- Record the attendee count and the source. "Interested" on LinkedIn is not a confirmed registration.

## 2. Identify anonymised registrants

- Rows with a named company and a specific title: search LinkedIn people with `<title> <company>` (add `Geneva` or `Switzerland`), then confirm on the profile's experience page.
- Classify each match: **strong** (exact title, company and location), **uncertain** (same company, different title), **not found**.
- Rows like "Small Company (sector)" or generic titles cannot be identified reliably; say so instead of guessing.

## 3. Rank

Score each person for Robin's goal (role or mission in Romandy):

1. Can hire or buy: Head/Director of Data, AI, Digital, CTO, COO in Geneva, Lausanne or Vaud.
2. Delivery firms that staff people: consultancies, IT services, AI studios.
3. Connectors: organisers, ecosystem leads, recruiters, investors.
4. Skip: off-target sectors, outside Switzerland, lead-generation agencies.

Present a short table: name, role and company, why relevant, match confidence, already contacted?

## 4. Draft

- Follow `docs/writing-style.md` and use only facts from `docs/profile.md`.
- Personalise one line per person from their real profile (read the experience page).
- Choose the channel per the cost rules in CLAUDE.md. Connection notes stay under 300 characters.
- Show all drafts and wait for Robin's approval before any send. Then use the `linkedin-outreach` skill.

## 5. Report

Summarise: identified, contacted, channel, cost, replies. Append sends to `data/outreach-log.csv`.
