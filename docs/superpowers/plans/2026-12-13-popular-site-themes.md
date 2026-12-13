# Popular-site themes implementation plan

**Spec:** docs/superpowers/specs/2026-12-13-popular-site-themes-design.md

Tasks (native execution, one commit per theme where practical):
- [ ] 1-10. Write each theme page; verify it loads with no console errors at 1440px and 390px (Playwright).
- [ ] 11. Capture `assets/thumbs/<slug>.jpg` for each.
- [ ] 12. Add a gallery section to `index.html` and a README section; update the structure counts (30 -> 40).
- [ ] 13. Push branch `claude/popular-site-themes`.

Review focus: horizontal overflow at 390px; keyboard operation of each signature interaction; reduced-motion; empty/edge input in the palette, slash menu and search.
