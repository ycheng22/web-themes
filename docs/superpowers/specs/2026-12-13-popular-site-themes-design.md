# Ten themes from popular sites: design

**Why:** the repo is a catalogue of homepage design directions. This set borrows the design language of ten widely admired websites (picked for design reputation and recognition, not review data).

**Goals:** ten new self-contained themes in `themes/<slug>/index.html`, each with a distinct layout, type and signature interaction; gallery cards, thumbnails and a README section matching existing conventions.

**Non-goals / anti-goals:** no logos, brand names, copy or assets from the source sites; no build step; no dependencies beyond Google Fonts; nothing that reads as an impersonation of a real site.

**Shared content (placeholder):** Juno Arai, designer-engineer; projects Tideline, Loomwork, Fieldnote, Murmur; sections hero, projects, skills, writing, about, contact; contact `hello@juno.example`.

**Constraints:** responsive to 390px; `prefers-reduced-motion` respected; keyboard reachable with visible focus; fonts from Google Fonts with system fallbacks.

**Approaches considered:** (a) ten near-identical templates re-skinned: cheap but defeats the catalogue; (b) ten bespoke single-file pages, each built around the source site's signature interaction (chosen); (c) a shared component library: adds a build step the repo avoids.

| Slug | Inspired by | Signature |
|---|---|---|
| gradient-rail | Stripe | mesh gradient, layered cards, live code/result panel |
| cmd-k | Linear | dark glow UI, working command palette |
| reveal | Apple | giant type, scroll-pinned product reveal |
| blocks | Notion | warm paper, draggable blocks, `/` menu |
| stays | Airbnb | photo-led cards, expanding search pill, category strip |
| now-playing | Spotify | colour blocks, persistent player bar |
| broadsheet | NYT | dense serif columns, lead story, edition date |
| geist-grid | Vercel | monochrome hairline grid, mono type, deploy log |
| multiplayer | Figma | canvas with live named cursors, draggable stickers |
| streak | Duolingo | chunky 3D buttons, XP and streak, lesson path |
