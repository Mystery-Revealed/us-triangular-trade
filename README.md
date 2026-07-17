# Triangular Trade Tracker

An animated Atlantic trade-route map for 8th Grade U.S. History (Unit 1 · Colonization).
Students click ports to see what was loaded and unloaded, and click cargo icons to trace
full loops across the ocean — including an honest, age-appropriate treatment of the
Middle Passage.

**TEKS:** 8.12B (how the transatlantic slave trade and free enterprise shaped colonial
economies), 8.10C (effects of migration, including forced migration), 8.11B (human
geographic factors and economic activity).

## Teacher note — please read before assigning

This app includes a **Middle Passage panel** (reachable from the West Africa port card
or the "Enslaved people" cargo icon). It is fixed, serious, age-appropriate copy — no
invented quotes, no gore, no auction or hold imagery. The interface itself marks the
route as different: the ship slows, the line turns a somber crimson, and the map dims
while it plays.

**We recommend previewing this panel together as a class** before turning students
loose to explore, and pairing the app with a short discussion afterward rather than
assigning it as silent, solo work. There is no scoring or timer on this topic by
design — the "Trace it" prompt is an invitation, not a task to complete quickly.

## What's in this repo

- `index.html` — the entire app (HTML/CSS/JS, self-contained, no build step, no
  server, no `localStorage`). Open it directly or serve it statically.
- `assets/` — six illustrations generated via Higgsfield MCP per the app spec's
  constrained art direction (semi-realistic, cool light, no gore, no depiction of
  people in bondage). Each is compressed to well under 400 KB.

## Hosting

Single static file — deploy on **GitHub Pages** (Settings → Pages → deploy from
`main`) and embed in Wix via **Embed → Embed a Site** with the GitHub Pages URL.
No environment variables, no backend, no database.

## Content & sensitivity

Built to the shared `US_History_Common_Build_Standards.md` (Union Blue palette, no
tan/parchment UI) and the sensitivity notes in this app's own spec
(`Triangular_Trade_Tracker_App_Spec.md`, Section 10):

- People are never called cargo in this app's language, and no crate icon is used for
  enslaved people — a human-figure icon is used instead, wherever it's needed.
- No gore, no hold diagrams, no auction scenes, no sound effects on the Middle Passage
  leg. Seriousness is carried by pacing, dimming, and plain words.
- Northern ports profited too — Boston's card says so directly, because 8.12B asks
  about the trade's effect on colonial economies, plural.

---
*Made for 8th Grade U.S. History · TEKS 8.12B, 8.10C, 8.11B*
