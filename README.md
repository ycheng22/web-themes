# Web themes

**Live site: https://ycheng22.github.io/web-themes/**

Homepage design directions for technologists, bloggers, designers, researchers and architects. Every theme is one self-contained HTML page with its own layout, typography and interaction. There is no build step.

Open `index.html` for a gallery of every theme. The gallery is also the home page of the live site above, served by GitHub Pages.

```
themes/                    60 themes: designer-engineer, animation-inspired, architecture-inspired, software/AI developer, popular-site and award-winning site
existing/                  twelve earlier directions exported from the openloop design system
existing/tokens.css        shared colour, spacing, radius and font tokens for existing/
openloop-design-system/    the design system source: tokens.json, component previews, notes
assets/thumbs/             preview images used by the gallery and this README
```

## Designer and engineer portfolios

Six new directions for one person who designs interfaces and builds them. They share the same content:
- a hero
- four projects: Tideline, Loomwork, Fieldnote and Murmur
- skills
- writing
- about and now
- contact

"Juno Arai" and every project, number and address are placeholders.

None of the six reuse a palette, typeface pairing or layout from the earlier set.

### Blueprint (`themes/blueprint`)
![Blueprint](assets/thumbs/blueprint.jpg)

- **Idea:** the portfolio as an engineering drawing set.
- **Look:** a cyanotype sheet with a fine grid, a border frame and zone rulers. The hero is an exploded isometric drawing of the four layers of the work: tokens, components, screens and code. It draws itself on load.
- **Sections:** projects are numbered sheets with orthographic drawings and a title-block strip (material, measure, scale, revision). Skills form a parts list, writing is a revision log, and contact is the drawing's title block with a live cursor readout.
- **Palette:** Prussian blue `#143a78`, chalk `#e9f0ff`, pencil yellow `#ffd447`, redline `#ff8a73`.
- **Type:** Archivo at expanded widths, with Sometype Mono.
- **Strongest:** instantly says "designs and builds". Every section has a natural engineering metaphor.
- **Weakest:** a dark blue page is heavy for long reading. Each project needs a line drawing.

### Specimen (`themes/specimen`)
![Specimen](assets/thumbs/specimen.jpg)

- **Idea:** the portfolio as a type specimen, set entirely in one variable family.
- **Hero:** the name, with metric lines (ascender, cap height, x-height, baseline) and four sliders for weight, width, slant and optical size. It morphs once on load.
- **Sections:**
  - Projects are "styles": each title is set in a different instance and grows heavier on hover.
  - Skills are a character set with a glyph inspector.
  - Writing is a waterfall, newest set largest.
  - About is a justified colophon with a drop cap.
  - Contact is a giant editable line of type that becomes the email body.
- **Palette:** lilac-grey paper `#ecebf3`, aubergine ink `#1a1530`, signal orange `#ff4f1f`.
- **Type:** Roboto Flex with Martian Mono.
- **Strongest:** the most refined and the cheapest to maintain, since everything is type.
- **Weakest:** it depends on Roboto Flex loading. Without the web font the axes do nothing.

### Riso (`themes/riso`)
![Riso](assets/thumbs/riso.jpg)

- **Idea:** the portfolio as a two-ink risograph zine.
- **Look:**
  - Fluorescent pink and blue overprint with multiply blending, halftone illustrations and paper grain.
  - The cover headline is printed twice, slightly out of register, and the pink plate drifts with the cursor.
  - Projects are taped-in, tilted prints.
- **Sections:** skills are a sticker sheet you can "peel" to read what each means in practice. Writing is the table of contents and about is a letter. Contact is a notice-board flyer with tear-off tabs.
- **Palette:** paper `#f1f1ec`, fluorescent pink `#ff48b0`, riso blue `#0078bf`, federal blue `#2e4a85` for text.
- **Type:** Anybody with Azeret Mono.
- **Strongest:** warm, memorable and clearly made by a person. Good for a designer who prints or makes things.
- **Weakest:** the tilts and blending cost some polish and scannability. Pink is never used for text, for contrast.

### Workbench (`themes/workbench`)
![Workbench](assets/thumbs/workbench.jpg)

- **Idea:** the portfolio as a one-bit desktop.
- **Desktop:** a dithered desktop, a menu bar with a live clock, desktop icons, and windows with hard shadows. You can:
  - drag the windows by their title bars;
  - open the Work folder to read a project;
  - type `help`, `work`, `skills` or `contact` into a working terminal;
  - draw in a small sketch app.
- **Below the desktop:** an "About this designer" panel, an installed-skills table and a documents list.
- **Palette:** slate desktop `#5b7f95`, window `#f2efe6`, black, selection blue `#2a4bd7`, title-bar yellow `#ffcc00`.
- **Type:** Silkscreen for chrome, Atkinson Hyperlegible for reading, Fragment Mono for the terminal.
- **Strongest:** the most playful. It shows interface craft directly, and the windows are real working prototypes.
- **Weakest:** a novelty if overused. On phones the windows stack into a plain column.

### Playground (`themes/playground`)
![Playground](assets/thumbs/playground.jpg)

- **Idea:** the portfolio as a Bauhaus toy.
- **Hero:** a small physics simulation in which every skill is a circle, square or triangle that falls, stacks, and can be grabbed and thrown. "Drop again" resets it.
- **Sections:** each project has a primary-colour geometric composition that rearranges on hover. The process is a real four-step sequence, writing rows carry rotating shape markers, and the footer CTA is a giant yellow disc.
- **Palette:** paper `#f6f5f0`, red `#e23d28`, blue `#2346c9`, yellow `#f4b81c`, black.
- **Type:** Unbounded with Manrope.
- **Strongest:** joyful and tactile. It proves motion and interaction skill in the first second.
- **Weakest:** the primaries and geometry say "design" more than "engineering". The physics needs care on low-power phones.

### Instrument (`themes/instrument`)
![Instrument](assets/thumbs/instrument.jpg)

- **Idea:** the portfolio as a piece of hardware, like a synthesiser faceplate.
- **Device:** a dark device on brushed aluminium with screws, a backlit LCD, and four program keys (Work, Skills, Writing, About) that switch the screen. A rotary knob steps through items by drag, scroll wheel or arrow keys. A 16-step sequencer plays the pattern you write with Web Audio.
- **Sections:** below the device the page becomes the manual: presets for projects, specifications for skills, firmware notes for writing, owner information for about, and support for contact.
- **Palette:** aluminium `#d6d7d2`, graphite `#1c1d1f`, signal orange `#ff5a1f`, LCD `#b9c4a6` with LCD ink `#26301f`.
- **Type:** Schibsted Grotesk with Doto (dot matrix) on the screen.
- **Strongest:** the strongest product-design statement. It reads as industrial design, interface design and engineering at once.
- **Weakest:** the device takes the whole first screen. Visitors who skip it need the manual below.

### Which to pick
- **Instrument or Blueprint** if the audience hires for product design and engineering together: hardware, tools and design systems.
- **Specimen** if typography and restraint are the brand.
- **Riso or Playground** if the work is expressive and the audience is creative studios.
- **Workbench** as a side project or "about me" page rather than a main portfolio.

## Animation-inspired themes

Eight directions that borrow techniques from animation and print, two for each audience:

| Audience | Placeholder person |
| --- | --- |
| Technology | Ren Okafor, platform engineer; Tomo Vega, game engineer |
| Blogger | Mika Sol, *Slow Pixels*; Theo Marsh, *The Long Reel* |
| Designer | Juno Arai; Lio Park |
| Researcher | Amara Lind, biophysicist; Sami Haddad, mathematician |

Every mascot, character and illustration is original and drawn in code. Nothing is copied from an existing film, game or comic.

### Technology

#### Miniature City (`themes/miniature-city`)
![Miniature City](assets/thumbs/miniature-city.jpg)

- **Borrows:** tilt-shift miniatures and isometric city builders.
- **Hero:** each building in an isometric diorama is a service. Hovering explains it, and little cars (requests) drive the roads.
- **Interaction:**
  - A night-shift toggle lights the windows and street lamps.
  - Projects are "districts".
  - System status is a departures board whose statuses flip like split-flap letters.
- **Palette:** pastel coral, teal, butter and lavender on pale sky.
- **Type:** Gabarito and Nunito Sans.
- **Best for:** infrastructure, platform and backend engineers. It makes invisible work visible and friendly.
- **Watch:** the diorama is hand-placed. Adding services means placing new buildings.

#### Pixel Quest (`themes/pixel-quest`)
![Pixel Quest](assets/thumbs/pixel-quest.jpg)

- **Borrows:** 8-bit platformers.
- **Hero:** a playable runner with an original robot sprite. Space, click or tap jumps. Collecting gems unlocks the matching skills in the inventory below, and landing on bugs "fixes" them.
- **Sections:** projects are a quest log with XP bars, writing is save files, and contact is a "Continue?" countdown.
- **Palette:** dusk bands of navy, plum, peach and sun on a dotted night grid.
- **Type:** Pixelify Sans with Rethink Sans for reading.
- **Best for:** game, graphics and creative-coding engineers.
- **Watch:** the game is a delight but not essential. Everything is also readable without playing.

### Blogger

#### Manga Panels (`themes/manga-panels`)
![Manga Panels](assets/thumbs/manga-panels.jpg)

- **Borrows:** manga page layout. The page is a comic page with slanted panel gutters, screentone dots and red sound-effect lettering.
- **Hero:** jittering radial speed lines.
- **Sections:**
  - Posts are panels of different sizes; hovering flips one into an inverted "impact frame".
  - Category chips filter the posts.
  - The newsletter sign-up sits in a speech balloon.
  - About is a four-panel strip.
- **Palette:** black, paper and one spot red.
- **Type:** Dela Gothic One and Zen Kaku Gothic New.
- **Best for:** opinionated personal blogs and essay newsletters.
- **Watch:** the panel grid needs a featured post with an illustration to feel full.

#### Old Reel (`themes/old-reel`)
![Old Reel](assets/thumbs/old-reel.jpg)

- **Borrows:** 1930s rubber-hose cartoons and silent-film title cards.
- **Opening:** a 3-2-1 film leader, which can be skipped.
- **Look:** live film grain and scratches, flicker, a vignette and sprocket strips. The intertitle has ornate corners, and an original vacuum-tube mascot bounces with squash and stretch.
- **Interaction:** sections open with an iris wipe as you scroll. Hovering a "reel" irises in its excerpt from the cursor position. The page ends on "The End".
- **Palette:** film black, silver and one sepia accent.
- **Type:** Limelight and Old Standard TT.
- **Best for:** history, culture and long-form storytelling blogs.
- **Watch:** keep the grain subtle for long reading; the leader runs once per visit.

### Designer

#### Clay Studio (`themes/clay-studio`)
![Clay Studio](assets/thumbs/clay-studio.jpg)

- **Borrows:** claymation and stop-motion.
- **Animation:** every idle movement runs at 6 to 12 frames per second, like stop-motion. Clay letters jitter, blobs "boil", an SVG wobble filter changes seed each frame, and a frame counter ticks in the header.
- **Look:** shapes are plasticine, with soft highlights, fingerprint texture and squash on press.
- **Process:** a six-frame stop-motion with onion skinning. Scrub it, click frames or press play.
- **Palette:** tomato, mustard, teal, sky and pink on mint felt.
- **Type:** Fredoka and Rubik.
- **Best for:** product and brand designers with a tactile, playful style.
- **Watch:** the hero scene is the signature. Real projects should get their own clay illustrations.

#### Pop-up Book (`themes/pop-up-book`)
![Pop-up Book](assets/thumbs/pop-up-book.jpg)

- **Borrows:** paper engineering.
- **Hero:** an open book whose right page pops up a layered paper scene (mountains, sun, hills, house, tree) that rises on load. The spread tilts with the pointer.
- **Sections:** project cards pop up their figures as they scroll into view. About has a working pull tab, writing is ribbon bookmarks, and contact is an envelope that opens to reveal the letter.
- **Palette:** paper white on a slate desk with indigo, coral, mint and mustard.
- **Type:** Young Serif and Work Sans.
- **Best for:** illustrators and product designers, especially in education and publishing.
- **Watch:** 3D transforms are kept shallow, and on phones the book flattens into a single page.

### Researcher

#### Powers of Ten (`themes/powers-of-ten`)
![Powers of Ten](assets/thumbs/powers-of-ten.jpg)

- **Borrows:** the classic continuous-zoom film idea.
- **Hero:** scrolling falls through sixteen orders of magnitude in one sticky stage: planet, forest canopy, leaf, plant cell, one photoreceptor protein. Each scene zooms continuously into the next.
- **Readouts:**
  - a field-of-view number and an exponent ruler;
  - a caption with the research and paper at that scale;
  - a background colour that shifts from space to the lab.
- **Sections:** papers can be filtered by scale.
- **Palette:** shifts with scale, with amber and violet accents.
- **Type:** Literata and Red Hat Mono.
- **Best for:** researchers whose work spans scales (ecology, biology, physics, climate).
- **Watch:** the zoom is long (about eight screens). Consider a "skip to papers" link for returning visitors.

#### Chalk Lecture (`themes/chalk-lecture`)
![Chalk Lecture](assets/thumbs/chalk-lecture.jpg)

- **Borrows:** blackboard lectures and hand-drawn explainer animation.
- **Look:** a framed chalkboard with dust, smudges and a chalk tray. The title writes itself stroke by stroke, and the update rule is chalked in yellow.
- **Hero interaction:**
  - Contour lines draw on.
  - Clicking anywhere on the loss surface runs a gradient descent with momentum and leaves a dotted chalk trail.
  - "Erase and redraw" sweeps a felt eraser across the board and starts again.
- **Sections:** research threads draw their chalk diagrams on scroll, papers are a numbered reading list, and teaching is a timetable.
- **Palette:** slate green with white, yellow, pink and blue chalk, framed in wood.
- **Type:** Caveat and Crimson Pro.
- **Best for:** academics and teachers in mathematics, machine learning, physics and economics.
- **Watch:** handwriting fonts are for headings only. Body text stays in a readable serif.

### Picking one
- **Technology:** Miniature City for infrastructure work, Pixel Quest for graphics and games.
- **Bloggers:** Manga Panels for punchy essays, Old Reel for history and storytelling.
- **Designers:** Clay Studio for tactile, playful work, Pop-up Book for illustration-led product design.
- **Researchers:** Powers of Ten when the work spans scales, Chalk Lecture when teaching is part of the identity.

## Architecture-inspired themes

Eight directions for an architect-designer. Each borrows the materials, geometry and spatial ideas of one building tradition.

All eight use the same placeholder practice, Oduya Architects (Nia Oduya), and the same projects (Tidewater Library, Cork House, Quay Market Hall, Vale Chapel). That keeps the comparison fair: only the design changes. All drawings are original and generated in code.

### Béton (`themes/beton`) · Brutalism
![Béton](assets/thumbs/beton.jpg)
- **Look:** board-marked concrete texture and a cantilevered massing.
- **Interaction:** a "Sun" slider sets the time of day. The blocks' shadows swing and lengthen, and the page warms toward evening.
- **Sections:** projects sit in deep concrete coffers with plan drawings and material facts. Three numbered rules sit on pillars, and contact is a dark "pour" band.
- **Palette:** concrete greys with one signal red.
- **Type:** Big Shoulders Display and Karla.
- **Best for:** civic and material-led practices.

### Deco Tower (`themes/deco-tower`) · Art Deco
![Deco Tower](assets/thumbs/deco-tower.jpg)
- **Look:** a gold-line tower elevation draws itself, with windows lighting up at random.
- **Interaction:** a brass elevator dial follows your scroll position floor by floor and opens into a floor list.
- **Sections:** projects are stepped-corner frames with sunburst headers and a gold shimmer on hover. Services are a lobby directory board, and contact is "the lobby".
- **Palette:** black lacquer, gold, cream and jewel tones.
- **Type:** Poiret One and Jost.
- **Best for:** hospitality, restoration and towers.

### Shoji (`themes/shoji`) · Japanese minimalism
![Shoji](assets/thumbs/shoji.jpg)
- **Look:** four paper screens with kumiko lattice slide open on load to reveal a raked gravel garden. You can drag each screen.
- **Sections:**
  - Projects are laid out as a tatami-mat floor plan.
  - Section names run vertically.
  - Principles are ma, light and timber.
  - About carries a hanko seal.
  - Contact is a noren curtain that parts on hover.
- **Palette:** washi, timber, sumi ink, moss and seal red.
- **Type:** Shippori Mincho and M PLUS 1.
- **Best for:** residential, landscape and craft-focused studios.

### Rose Window (`themes/rose-window`) · Gothic
![Rose Window](assets/thumbs/rose-window.jpg)
- **Look:** a stained-glass rose window whose petals are links that glow and name their destination.
- **Sections:** projects are four lancet windows of procedurally leaded glass. Coloured light pools drift as you scroll, and the journal is a "book of hours" with illuminated initials.
- **Palette:** nave stone with ruby, cobalt, gold, emerald and violet glass.
- **Type:** Cormorant Garamond and Alegreya Sans, with a blackletter wordmark.
- **Best for:** sacred buildings, conservation and lighting-led practices.

### Glass Pavilion (`themes/glass-pavilion`) · Mid-century modern
![Glass Pavilion](assets/thumbs/glass-pavilion.jpg)
- **Look:** a butterfly-roof glass house elevation.
- **Interaction:**
  - A floor plan is the main navigation: hover or tab to a room to preview its section, then click to go there.
  - The living room holds the work, the studio the process, the library the journal, the kitchen the about section, and the entry the contact.
  - The doorbell rings (two chimes) and reveals the email.
- **Palette:** walnut, olive, burnt orange, mustard and teal.
- **Type:** League Spartan and Lora.
- **Best for:** residential architects.

### Zellige (`themes/zellige`) · Islamic geometry
![Zellige](assets/thumbs/zellige.jpg)
- **Look:** a generative star-tile pattern inside a horseshoe (keyhole) arch.
- **Interaction:** switch the symmetry (6, 8, 10 or 12-fold) and the glaze palette.
- **Sections:** projects sit in a quartered courtyard garden around a fountain, the journal is an arcade of arches, and contact is a great patterned arch.
- **Palette:** plaster, deep blue, turquoise, emerald, terracotta and saffron.
- **Type:** Amiri and Mulish.
- **Best for:** courtyard, school and climate-responsive design.

### Brise-soleil (`themes/brise-soleil`) · Tropical modernism
![Brise-soleil](assets/thumbs/brise-soleil.jpg)
- **Look:** a facade of timber louvres that close and reopen on load, then turn with the pointer or scroll to reveal a jungle garden behind.
- **Sections:**
  - Louvre shadows fall across the content.
  - A vine grows down the page as you scroll.
  - Each project is shown through its breeze-block screen.
  - A passive-cooling strip has drifting wind marks.
- **Palette:** concrete, tropical greens, timber and sun yellow.
- **Type:** Syne and DM Sans.
- **Best for:** hot-climate and sustainable practices.

### Fracture (`themes/fracture`) · Deconstructivism
![Fracture](assets/thumbs/fracture.jpg)
- **Look:** shattered planes assemble, then break apart and drift with the pointer. An "Assemble" toggle puts them back together.
- **Sections:** the headline words come unstuck and "lines of force" cross the page. Project cards are tilted and clipped and straighten on hover. Contact is a sliced headline that rejoins on hover.
- **Palette:** white, black, steel grey and safety yellow.
- **Type:** Familjen Grotesk and Chivo Mono.
- **Best for:** experimental and competition-led practices.

### Picking one
- **Show material and permanence:** Béton.
- **Show craft and calm:** Shoji.
- **Show homes:** Glass Pavilion.
- **Show climate thinking:** Brise-soleil or Zellige.
- **Make a statement:** Fracture or Deco Tower.

## Software and AI developer themes

Eight directions for a software and AI engineer. Each borrows the look and the interaction model of a tool developers use every day, so the page itself shows the person knows the craft.

All eight use the same placeholder engineer, Ezra Lin, and the same projects (Relay, an LLM gateway; Sieve, an eval harness; Atlas, a search engine; Patchwork, a code-review agent). Only the design changes.

### Circuit Board (`themes/circuit-board`) · PCB
![Circuit Board](assets/thumbs/circuit-board.jpg)
- **Look:** purple solder mask, copper traces, gold mounting holes and white silkscreen labels. The hero is a QFP chip with Ezra's name on it.
- **Interaction:** green signals travel along traces from the CPU to each project chip; hovering a chip lights its trace and speeds up its signal. Three DIP switches power up the contact line.
- **Sections:** projects are ICs (U2 to U5), skills are a bill of materials of SMD parts, writing is a row of test points, and about is a revision block.
- **Type:** Chakra Petch and Share Tech Mono.
- **Best for:** embedded, infra and hardware-adjacent engineers.

### TUI (`themes/tui`) · terminal UI
![TUI](assets/thumbs/tui.jpg)
- **Look:** a full-screen terminal app in the Gruvbox dark palette, with box-drawn panes, an ASCII logo and an htop-style process list.
- **Interaction:** `j`/`k` move through projects, `1`–`4` switch views, `:` opens a command line (`help`, `open atlas`, `mail`, and a joke for `:q`). A log tails itself and a CPU graph ticks.
- **Type:** JetBrains Mono only.
- **Caveat:** keyboard-first by design; every action also works by click.
- **Best for:** backend and tooling engineers.

### Attention (`themes/attention`) · transformer internals
![Attention](assets/thumbs/attention.jpg)
- **Look:** a light, precise lab page in indigo, magenta and teal.
- **Interaction:** type any sentence, click a token, and see attention arcs and a full attention matrix. Three "heads" use different toy rules (neighbours, shared letters, look-back). The page says plainly that it is a toy, not a real model.
- **Sections:** sections are layers; each project block shows the topics it "attends to"; contact is an output distribution with "you" as the next token.
- **Type:** Sora and Fira Code.
- **Best for:** ML engineers and researchers.

### Git Graph (`themes/git-graph`) · version control
![Git Graph](assets/thumbs/git-graph.jpg)
- **Look:** a warm-white commit log with coloured branch lanes, hashes, refs, tags and real-looking diffs.
- **Interaction:** branch pills (main, projects, writing, about) highlight one lane and dim the rest. Contact is an uncommitted change; its button "commits" and opens mail.
- **Type:** Onest and Victor Mono.
- **Best for:** engineers whose career reads well as a timeline.

### Node Graph (`themes/node-graph`) · visual pipeline editor
![Node Graph](assets/thumbs/node-graph.jpg)
- **Look:** a dotted canvas with node cards and bezier wires, like ComfyUI or a workflow builder.
- **Interaction:** drag nodes by their headers and the wires follow. "Run graph" lights each node in order, animates data along the wires and prints a result in the Evaluate node.
- **Sections:** project cards each carry a mini graph; writing items are tagged by node type.
- **Type:** Inter Tight and Space Mono.
- **Caveat:** on phones the canvas becomes a simple stack of nodes.
- **Best for:** AI app and agent builders.

### Notebook (`themes/notebook`) · Jupyter
![Notebook](assets/thumbs/notebook.jpg)
- **Look:** markdown and code cells with `In [n]:` prompts, syntax colours and a kernel indicator.
- **Interaction:** "Run all" executes the cells in order. Outputs include a printed bio, a projects dataframe (click a row), a bar chart and a deprecation warning for `hype_level()`. Shift + Enter runs one cell.
- **Type:** Source Serif 4 and Source Code Pro.
- **Best for:** data scientists and ML engineers.

### Chat (`themes/chat-model`) · LLM chat interface
![Chat](assets/thumbs/chat-model.jpg)
- **Look:** a familiar chat layout in soft grey and teal, with a sidebar of questions.
- **Interaction:** suggested prompts or free text get streamed, scripted answers with collapsible tool calls, project cards and citations. A simple keyword router picks the answer; nothing is generated.
- **Type:** Instrument Sans and Recursive (mono axis).
- **Best for:** AI product engineers.

### Spreadsheet (`themes/spreadsheet`) · Excel or Sheets
![Spreadsheet](assets/thumbs/spreadsheet.jpg)
- **Look:** a spreadsheet with row and column headers, a formula bar, sheet tabs and a status bar.
- **Interaction:** cells hold real formulas (`SUM`, `IF`, ratios). Select a formula to shade the cells it reads; edit a number in the formula bar and dependent totals, shares and bars recalculate. Arrow keys move the selection.
- **Type:** Libre Franklin and Overpass Mono.
- **Caveat:** on phones the sheet scrolls sideways, as a real one would.
- **Best for:** data, analytics and fintech engineers.

## Popular-site themes

Ten directions that borrow the design language of widely admired websites: layout, type feel, colour logic and the signature interaction. They are picked for design reputation and recognition, not from review data. No logos, brand names, copy or assets from the source sites are used, and the names below only say where the idea came from.

All ten use the same placeholder designer-engineer, Juno Arai, and the same four projects as the designer and engineer set (Tideline, Loomwork, Fieldnote, Murmur). Only the design changes.

### Gradient Rail (`themes/gradient-rail`) · Stripe
![Gradient Rail](assets/thumbs/gradient-rail.jpg)
- **Look:** Gradient mesh behind a white page, skewed section bands and layered cards.
- **Interaction:** Fintech clarity. A drifting mesh gradient, layered cards and a live token playground: change the accent colour and corner radius and watch the code and the preview update.
- **Type:** Figtree and Source Code Pro.
- **Best for:** Product and fintech designers who want a polished, optimistic look.
- **Caveat:** The hero panel is the strongest hook; the rest is deliberately calm.

### Cmd-K (`themes/cmd-k`) · Linear
![Cmd-K](assets/thumbs/cmd-k.jpg)
- **Look:** Near-black with a violet glow, bordered panels and cursor-following card highlights.
- **Interaction:** Dark, precise and keyboard-first. A working command palette (Ctrl or Cmd + K) jumps between sections, opens projects, copies the email and toggles the theme.
- **Type:** Inter and JetBrains Mono.
- **Best for:** Engineers and tool builders.
- **Caveat:** Fast and credible, but dark UI is a heavier read for long text.

### Reveal (`themes/reveal`) · Apple
![Reveal](assets/thumbs/reveal.jpg)
- **Look:** White and black sections, giant tight headlines, a pinned phone and rounded bento tiles.
- **Interaction:** Huge type and whitespace. A pinned phone changes from tokens to components to screens as you scroll, then bento tiles and counting numbers.
- **Type:** Inter Tight and Inter.
- **Best for:** Mobile and product designers with one strong project.
- **Caveat:** Needs good imagery to match the confidence of the layout; on phones the pinned story is shorter.

### Blocks (`themes/blocks`) · Notion
![Blocks](assets/thumbs/blocks.jpg)
- **Look:** Warm paper, a cover, an emoji icon, a properties table, callouts, toggles and a database table.
- **Interaction:** Warm paper and a block editor. Drag or keyboard-reorder blocks, add new ones with + or a `/` menu, tick the to-dos and open toggles.
- **Type:** Inter and Newsreader.
- **Best for:** Writers, researchers and anyone who thinks in documents.
- **Caveat:** Quietest of the ten; edits live only in the tab.

### Stays (`themes/stays`) · Airbnb
![Stays](assets/thumbs/stays.jpg)
- **Look:** White, coral accent, large rounded cards and a floating search pill.
- **Interaction:** Photo-led listing cards with image carousels and hearts. The search pill and category strip really filter the projects; a sticky booking card sends the enquiry.
- **Type:** Plus Jakarta Sans.
- **Best for:** Freelancers and studios who sell projects like a catalogue.
- **Caveat:** The metaphor (stays, hosts, bookings) is playful and may not suit a serious brief.

### Now Playing (`themes/now-playing`) · Spotify
![Now Playing](assets/thumbs/now-playing.jpg)
- **Look:** A dark three-pane layout with generated cover art, a library list and a bottom player bar.
- **Interaction:** A music-player layout. Projects are albums: click one to play it in the persistent bottom bar, with working play, skip, shuffle, repeat and a seekable progress bar.
- **Type:** Figtree.
- **Best for:** Creators with work that is easy to browse as a collection.
- **Caveat:** Space-hungry: the sidebar hides on phones.

### Broadsheet (`themes/broadsheet`) · The New York Times
![Broadsheet](assets/thumbs/broadsheet.jpg)
- **Look:** Cream paper, a blackletter masthead, column rules and serif headlines.
- **Interaction:** A dense serif front page with a ticker, lead story, column rules, opinion row and most-read list. Text size and a night edition are built in.
- **Type:** UnifrakturCook, Playfair Display, Source Serif 4 and Libre Franklin.
- **Best for:** Writers, journalists and researchers.
- **Caveat:** Dense by design; the three-column front page collapses to one column on phones.

### Geist Grid (`themes/geist-grid`) · Vercel
![Geist Grid](assets/thumbs/geist-grid.jpg)
- **Look:** White or black with hairline grid lines, crosshair corners and a mono accent. It follows the system colour scheme.
- **Interaction:** Monochrome with hairline grid lines and crosshairs. "Deploy portfolio" streams a build log, and projects appear as a deployments table.
- **Type:** Geist and Geist Mono.
- **Best for:** Developers and infrastructure engineers.
- **Caveat:** Minimal copy and few images, so the content has to carry it.

### Multiplayer (`themes/multiplayer`) · Figma
![Multiplayer](assets/thumbs/multiplayer.jpg)
- **Look:** A light dotted canvas with lime, purple, pink and yellow blocks and a floating toolbar.
- **Interaction:** A bright design canvas. Simulated named cursors roam, stickers and project frames are draggable, the headline selects with handles, and a comment tool drops pins.
- **Type:** Inter and Space Mono.
- **Best for:** Product designers and design-system people.
- **Caveat:** Dragging works best with a pointer; on phones the stickers stay put.

### Streak (`themes/streak`) · Duolingo
![Streak](assets/thumbs/streak.jpg)
- **Look:** White, saturated green, blue and orange, and buttons with a thick bottom edge.
- **Interaction:** Chunky 3D buttons and a lesson path. Each project is a lesson with a one-question quiz that earns XP and extends the streak; finishing all four unlocks the email.
- **Type:** Nunito.
- **Best for:** Education, consumer and gamified products.
- **Caveat:** A gamified page is a bold choice for senior or enterprise clients.

### Picking one
- **Cmd-K or Geist Grid** for engineers and tool builders.
- **Reveal or Gradient Rail** for product design with one or two flagship projects.
- **Blocks or Broadsheet** if writing is the main thing.
- **Multiplayer or Stays** for studios and freelancers who want a lively, human page.
- **Now Playing or Streak** for creative and consumer work where play is the point.

## Award-winning site themes

Twenty directions taken from the most decorated sites on the main web-design award platforms. Awwwards is the primary source. Annual Site of the Year titles were picked first, then Sites of the Month, then Sites of the Day that also won a Developer Award or an FWA or CSS Design Awards prize. Two sites were dropped because their signature mechanic was already covered by an existing theme (comic panels and a physics playground).

Each page is built around the source site's signature interaction, not its look alone. The originals mostly run on WebGL; these re-creations use canvas 2D, SVG and CSS 3D, with no library beyond Google Fonts. No logos, names, copy, footage or 3D assets from the source sites are used, and the names below only say where the idea came from. Content is the same placeholder designer-engineer, Juno Arai, and the same four projects as the other sets.

Award sources: the Awwwards annual winners, the Awwwards Hall of Fame and the Awwwards Sites of the Month listings. The design notes are in `docs/superpowers/specs/2026-12-13-award-site-themes-design.md`.

### Pole Position (`themes/pole-position`) · Lando Norris, Awwwards Site of the Year 2025
![Pole Position](assets/thumbs/pole-position.jpg)
- **Look:** Black with acid lime, condensed racing type, a signature scrawl and a helmet.
- **Interaction:** Scrolling the page is a lap. A HUD shows the lap timer, speed from scroll velocity, the current sector and a car dot moving round a track map. Clicking the helmet cycles the livery colours.
- **Type:** Anton, Barlow Condensed, Caveat and JetBrains Mono.
- **Best for:** High-energy personal brands and anyone who likes a dashboard.
- **Caveat:** The fixed HUD is loud; on phones it shrinks to a single bar.

### Tiny Planet (`themes/tiny-planet`) · Messenger, Awwwards Developer Site of the Year 2025
![Tiny Planet](assets/thumbs/tiny-planet.jpg)
- **Look:** Pastel sky, a round green planet and little houses.
- **Interaction:** Walk around the planet with the arrow keys, the on-screen buttons or by dragging. Reaching a house opens its letter and ticks it off the delivery list.
- **Type:** Fredoka and Gaegu.
- **Best for:** Playful designers and illustrators.
- **Caveat:** Walking is slower than reading, so every letter is repeated on paper below the planet.

### Ice Core (`themes/ice-core`) · Igloo Inc, Awwwards Site of the Year 2024
![Ice Core](assets/thumbs/ice-core.jpg)
- **Look:** Deep navy, an ice-blue point cloud and a thin technical frame.
- **Interaction:** A rotating igloo of about 2,000 points tilts with the cursor and fades as you scroll. Labels decode from scrambled glyphs on hover, focus and when they enter the screen.
- **Type:** Unbounded and IBM Plex Mono.
- **Best for:** Deep-tech, crypto and research engineers.
- **Caveat:** The scramble effect is fun once; it is kept to labels so body text stays readable.

### Liquid Lab (`themes/liquid-lab`) · Lusion, Awwwards Site of the Year 2023
![Liquid Lab](assets/thumbs/liquid-lab.jpg)
- **Look:** Off-white, one electric blue and very large tight type.
- **Interaction:** Blue blobs merge like liquid with spring physics and follow the cursor. Clicking drips three drops that fall, bounce and fade.
- **Type:** Manrope.
- **Best for:** Motion and creative developers.
- **Caveat:** The goo is an SVG filter, so it is heavier on low-end phones than a static hero.

### Fuel Line (`themes/fuel-line`) · Prometheus Fuels, Awwwards Site of the Year (Hall of Fame)
![Fuel Line](assets/thumbs/fuel-line.jpg)
- **Look:** Dark industrial, amber accents and condensed uppercase headings.
- **Interaction:** A pipe beside the content fills as you scroll and lights up at each stage: capture, convert (skill gauges), refine (writing), output and delivery.
- **Type:** Archivo and DM Mono.
- **Best for:** Climate, energy and hardware-adjacent engineers.
- **Caveat:** The Hall of Fame lists this site as a Site of the Year without a year we could confirm.

### Toy Car (`themes/toy-car`) · Bruno Simon, Awwwards Developer Award of the Year 2019
![Toy Car](assets/thumbs/toy-car.jpg)
- **Look:** Sand-coloured ground seen from above, toy-bright crates and skid marks.
- **Interaction:** Drive a little car with W, A, S, D or the arrows (or the on-screen pad). Bumping a crate opens its project; pushing each crate onto its matching pad files it.
- **Type:** Chakra Petch and Nunito.
- **Best for:** Creative developers who want the portfolio to be a toy.
- **Caveat:** It is a game first, so all content is repeated in a plain layout below.

### Pinned Story (`themes/pinned-story`) · Terminal Industries, Awwwards Site of the Month September 2025
![Pinned Story](assets/thumbs/pinned-story.jpg)
- **Look:** Near-black, a single orange signal colour and big tight sans type.
- **Interaction:** A five-step pinned story: the left column steps through intake, system, build, ship and scale while the right panel wipes between visuals. Rows wipe orange on hover.
- **Type:** Inter Tight and Martian Mono.
- **Best for:** Product engineers telling a process story.
- **Caveat:** Pinned scrolling takes five screens of height; skimmers can use the nav.

### The Thread (`themes/the-thread`) · MindMarket, Awwwards Site of the Month December 2025
![The Thread](assets/thumbs/the-thread.jpg)
- **Look:** Warm paper, black outlines, one red line and a hand-drawn character.
- **Interaction:** A single red line draws itself through the whole page as you scroll, with a dot at its tip. Project cards stack and shrink as the next one slides over them.
- **Type:** Bricolage Grotesque and Patrick Hand.
- **Best for:** Friendly studios and illustrators.
- **Caveat:** The hand-drawn charm reads less serious than most of the other themes.

### Hundred Seconds (`themes/hundred-seconds`) · 100 Lost Species, Awwwards Site of the Day October 2025
![Hundred Seconds](assets/thumbs/hundred-seconds.jpg)
- **Look:** Museum catalogue: light serif numerals, specimen squares and a red accent.
- **Interaction:** A 100-second clock erases one of 100 design details every second. Click a square (or use the arrow keys and Enter) to keep it. The clock can be paused, pauses when the tab is hidden, and starts paused for visitors who prefer reduced motion.
- **Type:** Fraunces and IBM Plex Mono.
- **Best for:** Writers and designers with a point of view.
- **Caveat:** A page that erases itself is a statement, not a neutral portfolio.

### Watercolour (`themes/watercolor`) · David Whyte Experience, Awwwards Site of the Month January 2025
![Watercolour](assets/thumbs/watercolor.jpg)
- **Look:** Warm paper grain, a classical serif and soft pigment colours.
- **Interaction:** The cursor leaves watercolour blooms that dry slowly. Project cards open with a press and hold (or by holding Enter or Space). The brush can be switched off.
- **Type:** Cormorant Garamond and Karla.
- **Best for:** Writers, poets and calm, reflective portfolios.
- **Caveat:** Long-press is not an obvious gesture, so each card says "Hold to read".

### Metamorphosis (`themes/metamorphosis`) · Hatom, Awwwards Site of the Day, FWA and CSSDA Site of the Month
![Metamorphosis](assets/thumbs/metamorphosis.jpg)
- **Look:** Pastel backgrounds that change per stage, a cartoon creature and wide display type.
- **Interaction:** Over five scroll stages an egg wobbles, cracks, hatches, grows wings and flies. Its eyes follow the cursor, cursor speed bends it with a displacement filter, and a dot field moves away from the pointer.
- **Type:** Syne and Outfit.
- **Best for:** Playful brands and product storytellers.
- **Caveat:** The creature carries the page, so the copy has to stay short.

### Orbit Debris (`themes/orbit-debris`) · Omega Clearspace, Awwwards Site of the Day August 2024
![Orbit Debris](assets/thumbs/orbit-debris.jpg)
- **Look:** Space black, white hairlines and a mission-orange accent.
- **Interaction:** A wireframe globe turns into a solid model as you scroll, 900 bits of debris clear away, and the four projects orbit as selectable satellites (on the globe or from a list).
- **Type:** Sora and Azeret Mono.
- **Best for:** Aerospace, infrastructure and systems engineers.
- **Caveat:** The globe is decorative; the content lives in a narrow left column.

### Alcoves (`themes/alcoves`) · Cartier Watches & Wonders 2025, Awwwards Site of the Month August 2025
![Alcoves](assets/thumbs/alcoves.jpg)
- **Look:** Dark green, brass hairlines, velvet curtains and a high-contrast serif.
- **Interaction:** Six arched alcoves, each opened by a different gesture: hover and wait, turn a dial, knock three times, press and hold, slide a panel, pull a cord. Every alcove also has a plain Reveal button.
- **Type:** Bodoni Moda and Jost.
- **Best for:** Luxury, craft and anyone who likes a hidden detail.
- **Caveat:** Discovery is slow by design; the Reveal buttons are there for visitors in a hurry.

### Keyframes (`themes/keyframes`) · Anime.js, Awwwards Site of the Month May 2025
![Keyframes](assets/thumbs/keyframes.jpg)
- **Look:** Charcoal with a six-colour palette, code comments as labels.
- **Interaction:** One timeline bar at the bottom drives every animation on the page through `document.getAnimations()`: play, pause, scrub and change speed. A dot grid staggers from a chosen origin, and each project is shown as an easing curve.
- **Type:** Instrument Sans and Space Mono.
- **Best for:** Motion designers and front-end engineers.
- **Caveat:** Constant motion everywhere; it starts paused for reduced-motion visitors.

### Brand Grid (`themes/brand-grid`) · Dropbox Brand, Awwwards Site of the Month February 2025
![Brand Grid](assets/thumbs/brand-grid.jpg)
- **Look:** A bright tile grid of flat colours and bold geometric shapes, like brand guidelines.
- **Interaction:** Each tile expands into a full-screen section with a clip-path animation, with next and previous buttons between sections. Esc closes and focus goes back to the tile.
- **Type:** Hanken Grotesk and Fragment Mono.
- **Best for:** Brand and identity designers.
- **Caveat:** Everything sits one click deep, so the home grid has to do the selling.

### Object Study (`themes/object-study`) · Oryzo AI, Awwwards Site of the Month April 2026
![Object Study](assets/thumbs/object-study.jpg)
- **Look:** Light grey product-launch layout with one CSS 3D object and an orange accent.
- **Interaction:** On scroll the object turns in 3D, flattens into a dimensioned drawing, then explodes into four layers, one per project. The footer is a particle field that spells the name and scatters away from the cursor.
- **Type:** Geologica and Red Hat Mono.
- **Best for:** Industrial, product and design-system designers.
- **Caveat:** The 3D is stacked CSS layers, convincing at a glance but not a real model.

### Diorama (`themes/diorama`) · The Renaissance Edition, Awwwards Site of the Month February 2026
![Diorama](assets/thumbs/diorama.jpg)
- **Look:** A painted landscape seen through a stone arch, parchment and gilt frames.
- **Interaction:** Six painted planes move in parallax with the cursor and scroll. A lens follows the cursor and shows the underdrawing beneath the paint: grid lines, notes and a figure that was painted out. A button reveals the whole underdrawing.
- **Type:** IM Fell English and EB Garamond.
- **Best for:** Illustrators, historians and storytellers.
- **Caveat:** The scene is simple vector shapes; it suggests a painting rather than imitating one.

### Moon Map (`themes/moon-map`) · 21 Hrs On The Moon, Awwwards Site of the Day July 2026
![Moon Map](assets/thumbs/moon-map.jpg)
- **Look:** A procedural grey lunar surface, black UI and a yellow signal colour.
- **Interaction:** Drag and zoom the surface (Ctrl or Cmd + scroll, the buttons, or the arrow keys) and fly to five landing sites from the map or a list. A minimap tracks the view, and two mission clocks count up and down.
- **Type:** Chivo and Chivo Mono.
- **Best for:** Space, mapping and data-visualisation people.
- **Caveat:** Plain scroll is left to the page, so zooming needs a modifier key.

### Infinite Gallery (`themes/infinite-gallery`) · Julien Calot, Awwwards Site of the Day July 2026
![Infinite Gallery](assets/thumbs/infinite-gallery.jpg)
- **Look:** Off-white, small sans captions and a wall of generated poster artwork.
- **Interaction:** The grid wraps endlessly in every direction. Drag it, flick it with momentum or use the arrow keys, and it skews with the drag speed. Clicking a card opens a detail view; an Index toggle shows the same twelve works as a list.
- **Type:** Inter and Newsreader.
- **Best for:** Photographers, art directors and visual designers.
- **Caveat:** The infinite wall hides the order; the Index view is the way to read it.

### Statement (`themes/statement`) · MONOLOG, Awwwards Site of the Day July 2026
![Statement](assets/thumbs/statement.jpg)
- **Look:** Off-white, huge condensed caps and a single ultramarine accent.
- **Interaction:** Each letter of the hero thickens as the cursor gets close (a variable-font weight axis). Index rows show a floating image preview that follows the cursor. About opens as a full-screen dialog, and the contact marquee speeds up on hover.
- **Type:** Big Shoulders Display and Familjen Grotesk.
- **Best for:** Studios and senior designers who want a confident first line.
- **Caveat:** The previews depend on a mouse; touch users get the plain list.

### Picking one
- **Pole Position, Statement or Pinned Story** for a confident, fast personal brand.
- **Toy Car, Tiny Planet or Metamorphosis** if play is part of the pitch.
- **Ice Core, Orbit Debris or Moon Map** for deep-tech, space and systems work.
- **Keyframes, Liquid Lab or Object Study** for motion and creative developers.
- **Watercolour, Diorama or Alcoves** for slow, crafted, story-led portfolios.
- **Brand Grid or Infinite Gallery** for visual and brand designers with a lot to show.
- **The Thread, Fuel Line or Hundred Seconds** when the page should make one argument from top to bottom.

## openloop design system (`existing/`)

Twelve earlier directions, exported unchanged from the openloop Design System artifact. Each page links `existing/tokens.css`, which is generated from `openloop-design-system/tokens.json`, and sets its theme with `data-theme` on `<html>`.

| Folder | Direction | Theme |
| --- | --- | --- |
| `editorial-minimal` | Editorial Minimal | `editorial` |
| `ai-research-lab` | AI Research Lab | `lab` |
| `bento-product` | Bento Product | `bento` |
| `bento-systems` | Bento Systems | `bento` |
| `intelligent-editorial` | Intelligent Editorial | `intelligent` |
| `vectorlab-handbook` | Vectorlab Handbook | `vectorlab` |
| `vectorlab-journal` | Vectorlab Digital Science Journal | `journal` |
| `swiss-journal` | Swiss Scientific Journal | palette inside the page |
| `research-observatory` | Modern Research Observatory | palette inside the page |
| `field-journal` | Technical Field Journal | palette inside the page |
| `design-magazine` | Computational Design Magazine | palette inside the page |
| `knowledge-platform` | Premium Knowledge Platform | palette inside the page |

`openloop-design-system/README.md` is the brand book, and `exploration-2.md` compares the five Vectorlab concepts.

## Notes
- **Fonts:** all fonts load from Google Fonts. Offline, pages fall back to system fonts and the Specimen axes stop working.
- **Accessibility:** every page is responsive down to 390px wide and respects `prefers-reduced-motion`. Every interactive element is keyboard reachable with a visible focus ring.
- **Content:** all names, projects, metrics and contact addresses are placeholders.
