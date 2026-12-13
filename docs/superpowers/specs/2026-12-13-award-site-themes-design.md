# Twenty themes from award-winning sites: design

**Why:** extend the catalogue with the design language of the most decorated sites on the main web-design award platforms. Awwwards is the primary source (its annual Site of the Year titles rank above Site of the Month, which ranks above Site of the Day); FWA, CSS Design Awards and the Webbys are used as tie-breakers.

**Selection rule:** annual titles first, then Sites of the Month, then Sites of the Day that also hold a Developer Award or an FWA/CSSDA award. Sites whose signature mechanic duplicates an existing theme (comic panels, physics playground) were dropped.

**Goals:** 20 self-contained pages in `themes/<slug>/index.html`, each built around the source site's signature mechanic, re-created without WebGL libraries (canvas 2D, SVG, CSS 3D). Gallery cards, 960x600 thumbnails, a README section that names the award behind each pick.

**Anti-goals:** no logos, names, copy, footage or 3D assets from the source sites; no dependency beyond Google Fonts; nothing that would pass as the original site.

**Content:** the shared placeholder designer-engineer Juno Arai and the projects Tideline, Loomwork, Fieldnote and Murmur; contact `hello@juno.example`.

**Constraints:** responsive to 390px, `prefers-reduced-motion` respected, every interaction reachable by keyboard; anything time-based (the 100-second page) can be paused.

| Slug | Source site | Award | Signature mechanic |
|---|---|---|---|
| pole-position | Lando Norris | Awwwards Site of the Year 2025 + Users' Choice | scroll is a lap: track map, sector times, speed from scroll velocity |
| tiny-planet | Messenger | Awwwards Developer Site of the Year 2025 | walk around a tiny planet and deliver letters (sections) |
| ice-core | Igloo Inc | Awwwards Site of the Year 2024 | rotating ice point cloud, scramble-decode type |
| liquid-lab | Lusion v3 | Awwwards Site of the Year 2023 | gooey liquid blobs that follow and split from the cursor |
| fuel-line | Prometheus Fuels | Awwwards Site of the Year (Hall of Fame) | scroll fills a capture-to-fuel pipeline |
| toy-car | Bruno Simon portfolio | Awwwards Developer Award of the Year 2019 | drive a toy car into project crates |
| pinned-story | Terminal Industries | Awwwards SOTM Sep 2025, CSSDA WOTD | CSS-led pinned scroll story, no WebGL |
| the-thread | MindMarket | Awwwards SOTM Dec 2025 | one hand-drawn line threads the whole page; stacked cards |
| hundred-seconds | 100 Lost Species | Awwwards SOTD Oct 2025 | a 100-second countdown erases the page |
| watercolor | David Whyte Experience | Awwwards SOTM Jan 2025, FWA, CSSDA | cursor paints watercolour; long-press reveals |
| metamorphosis | Hatom | Awwwards SOTD, FWA and CSSDA SOTM | an egg hatches into a creature over five scroll stages |
| orbit-debris | Omega Clearspace | Awwwards SOTD Aug 2024 | wireframe globe turns solid on scroll; projects orbit as satellites |
| alcoves | Cartier Watches & Wonders 2025 | Awwwards SOTM Aug 2025 + Developer Award | six alcoves, each hiding a gesture to discover |
| keyframes | Anime.js | Awwwards SOTM May 2025 | one timeline scrubber drives every animation on the page |
| brand-grid | Dropbox Brand | Awwwards SOTM Feb 2025 | brand-guideline tile grid that expands into sections |
| object-study | Oryzo AI | Awwwards SOTM Apr 2026 + Developer Award | one object, 3D to 2D to 3D on scroll; particle footer |
| diorama | The Renaissance Edition | Awwwards SOTM Feb 2026 | painted parallax planes with a lens that reveals a hidden layer |
| moon-map | 21 Hrs On The Moon | Awwwards SOTD Jul 2026 | drag and zoom a lunar surface with mission hotspots |
| infinite-gallery | Julien Calot | Awwwards SOTD Jul 2026 | endless draggable grid with velocity skew |
| statement | MONOLOG | Awwwards SOTD Jul 2026 + Developer Award | kinetic statement hero, index rows with cursor image preview |
