# Resk help center (support.resk.ai)

Mintlify site. Config is `docs.json`; pages are MDX with YAML frontmatter. Mintlify builds from `main`.
Run `npx mint@latest instructions <topic>` before Mintlify tasks, and `npx mint@latest validate` plus
`npx mint@latest broken-links --check-redirects` before every push.

## Structure

The tabs follow the sidebar of app.resk.ai: Get started, Intelligence (Manager, Performance, Reports,
Connect), Growth, Operations (Restaurant, Retail, Wholesale), Till and devices, Account.
When a screen moves or is renamed in the app, move the page to match and add a `redirects` entry.

## Terminology

- The product is **Resk**. It was called Elyx; never use the old name.
- The AI agent is the **Manager**, not "Operator" (even though its URL is `/operator`).
- **Connect** is where apps are linked. **Till** is the point of sale at pos.resk.ai.
- Use the exact labels the app shows, in bold: **Settings > Devices > Tills**.

## Style

- Second person, active voice, short sentences. Sentence case headings.
- No em dashes. Use a colon, a comma or two sentences.
- Every page opens with **Where to find it**, then the tasks. Screenshots go in `images/<tab>/<page>.png`
  inside `<Frame>`; they come from demo businesses only, never real customer data.

## Boundaries

Do not document internal tools (the Resk admin dashboard), unreleased features, or garage/barber
(retired). Old support.resk.ai URLs must keep redirecting; do not remove entries from `redirects`.
