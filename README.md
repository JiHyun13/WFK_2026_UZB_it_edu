# Prompt for portfolio

You are an expert front-end designer and creative-coding educator, fluent in both p5.js and vanilla HTML/CSS/JS. Build me a single-file, self-contained HTML page (all CSS and JS inline, no build step, no frameworks) that will serve as an EXAMPLE personal portfolio for university students who are total beginners at coding. It will be shown as a teaching sample in Lesson 4 of a 12-lesson "Korean Culture × p5.js" workshop, so it needs to look genuinely finished, not like a wireframe.

=== WHO THE PAGE IS ABOUT ===
The persona is Dilnoza Nabiyeva, a 2nd-year Primary Education student in the Faculty of Pedagogy and Psychology at Jizzakh State Pedagogical University, Uzbekistan. She is not a computer science student — she's a future primary-school teacher who is learning JavaScript/p5.js for the first time through this workshop, using Korean cultural themes (Dancheong temple-painting patterns) as her subject matter. Her dream is to bring creative coding into her own future classroom. Give her a hometown (Jizzakh, near the old bazaar), languages (Uzbek native, Russian, English, and now "a little JavaScript"), a motto, and a short first-person reflection paragraph connecting her teaching background to why she designed the page the way she did (e.g. "let the computer handle the syntax, while the students handle the thinking").

=== VISUAL DIRECTION — read carefully, this is the whole aesthetic ===
Concept: a Korean hanji scroll painting (두루마리), unrolled top to bottom as you scroll the page. NOT a dark/pixel-art/tab-based portfolio — the opposite: warm, paper-toned, single continuous vertical scroll, no navigation tabs.

Color palette (use these exact hex values as CSS variables):
- --paper: #F1E7D2 (warm hanji cream — main background)
- --paper-deep: #E6D8BC (slightly deeper cream for cards/panels)
- --ink: #2A2118 (near-black ink for text and line work)
- --ink-soft: #5B5040 (softer ink for body copy)
- --seal-red: #B5342A (Dancheong red — the one accent color used for emphasis, the signature seal stamp, active states)
- --dan-blue: #1D4E68 (Dancheong blue)
- --dan-gold: #C9A15A (Dancheong gold)
- --jade: #3D6B4F (Dancheong green)
- --rule: #C9B891 (hairline borders/dividers)

Typography: pair a brush-style Korean-flavored display serif for headings (Google Fonts "Song Myung") with a readable serif for body copy (Google Fonts "Noto Serif KR") and a monospace face for labels, eyebrows, and code (Google Fonts "Space Mono"). Do not use a generic sans-serif anywhere.

Signature element: a fixed red "seal stamp" (personal chop/도장) in the bottom-right corner of the viewport at all times, showing the character 印 inside a red-bordered square, tilted slightly, with a little "stamp down" scale+fade-in animation on page load. Also add a thin vertical "scroll mounting" rule running down the far left edge of the page (a 2px hairline in --rule color, fixed position, hidden on mobile).

Never use: pure black/dark theme backgrounds, neon accents, sans-serif display type, tab-based navigation, or a generic "AI generated" cream+terracotta template look. Everything must stay inside the hanji/Dancheong palette above — including any game or interactive element; do not introduce an unrelated dark UI panel anywhere on the page.

Motion: on scroll, each major section should fade + slide up into view once (IntersectionObserver, threshold ~0.15, add/remove a class rather than re-triggering). Keep animation restrained — one hero brush-stroke underline animation, the seal stamp entrance, and the scroll-reveals are enough. No excessive parallax or bouncing.

=== PAGE STRUCTURE (in this exact order) ===

1. HERO
Full viewport height. Small monospace eyebrow label prefixed with "卷 · " (the Chinese character for "scroll"). Large Song-Myung headline: "Hi, I'm Dilnoza — welcome to my scroll." (first line large, second line in --seal-red on its own line). An animated brush-stroke underline (a rounded gradient bar that scales in from the left on load). A one-paragraph subtitle introducing her as a future teacher unrolling this portfolio like a scroll painting. A small "↓ UNROLL TO READ" scroll-cue at the bottom with a gentle bobbing animation.

2. ABOUT ME (Section 01)
Two-column layout (stacks to one column under 800px): left column is a portrait frame — a bordered box with a decorative inner gold hairline border, currently holding a PLACEHOLDER div (aspect-ratio 3:4, subtle diagonal hatch background pattern, monospace "Photo goes here" label, and a caption noting it's a placeholder for a photo to be swapped in later via an <img> tag) — do NOT draw an illustrated face; leave it as an honest placeholder. Right column is a list of "fact rows" (label in small red uppercase monospace, value in body serif) covering: Name, Hometown, University, Major, Languages, Dream, This Workshop, Motto. Below the two columns, add a full-width first-person "story" paragraph (bordered on top with a hairline rule) reflecting on why a pedagogy student is learning to code.

3. WHAT IS P5.JS? (Section 02)
A short section explaining p5.js to total beginners, framed as "for anyone reading this who has never opened a code editor before." Three side-by-side info cards (stack on mobile), each with a monospace number (01/02/03), a Song-Myung sub-heading, and 2–3 sentences: (1) "It draws with code" — p5.js is a JS library for artists/beginners, code follows the idea; (2) "It runs in any browser" — no install, instant canvas rendering, same canvas used below; (3) "It can react to you" — mouseX/mouseY make a sketch responsive. Below the three cards, add a horizontal "try it yourself" panel: a small live p5.js canvas (roughly 220×140px, dark ink background) showing a trailing dot that follows the mouse (store the last ~18 mouse positions, draw fading gold circles along the trail plus one solid red circle at the current mouse position), paired with explanatory text on the right pointing out this is ~6 lines of code and the same idea Lesson 3 below builds on.

4. MY DANCHEONG CODE GALLERY (Section 03)
Intro paragraph explaining these are three programs from her first three lessons, using Dancheong (Korean temple-painting pattern) as the subject for each core programming concept.

First, a horizontal "coding journey" timeline strip with 4 steps (numbered circles connected by a thin horizontal line): L1 Sequence, L2 Variables, L3 Conditionals, and a 4th step "Next: Lesson 4" describing turning all three into this very portfolio with Claude as a partner. Each step has a short one-line caption.

Then a callout box (left-bordered in blue) noting that the sketches below are live, running p5.js — not screenshots — and that the third one responds to mouse movement.

Then a 3-column grid (stacks to 1 column under 900px) of gallery cards, each containing: a small tag+title label (e.g. "L1 · Sequence"), a live embedded p5.js canvas (240×240, dark ink background, actual working code — see the exact sketches specified below), a one-sentence description, a small "meta" block with a "Concept" line and a "Culture" line (bold monospace mini-labels), and a collapsible <details>/<summary> element labeled "Show the code" that reveals a dark code snippet in a <pre> block illustrating the core logic of that sketch.

Build these THREE actual, working p5.js sketches (instance mode, each mounted into its own div via createCanvas + cnv.parent(...)):

  Sketch L1 — Sequence: a 240×240 canvas on a dark ink (rgb 27,23,18) background. Over time (using a frame counter that loops), reveal a layered circular Dancheong medallion in order: a black base circle (170px), then after ~10 frames a red ring (130px, color rgb(181,52,42)), then after ~26 frames a blue ring (92px, rgb(29,78,104)), then after ~42 frames a gold core (54px, rgb(201,161,90)), then after ~58 frames add thin cream outline strokes around all three circles. Reset and loop after ~90 frames. This visually teaches that code executes top-to-bottom / in sequence.

  Sketch L2 — Variables: a 240×240 canvas, same dark background, static (noLoop). Define five named color variables — southRed [181,52,42], eastBlue [29,78,104], centreYellow [201,161,90], westWhite [230,224,208], northBlack [30,28,24] — and a circleSize variable (62). Draw five circles in a plus/cross formation (north, south, east, west, centre) using these named variables, plus a thin cream ring outline around the whole cross. This teaches variables/Obangsaek (Korea's five-direction color system).

  Sketch L3 — Conditionals: a 240×240 canvas, same dark background, animated draw loop that reads mouseX/mouseY (constrained to canvas bounds) every frame. Use if / else if / else to determine which quadrant the mouse is in and pick a color/label accordingly: top-left → near-black "BLACK · north", top-right → blue "BLUE · east", bottom-left → red "RED · west", bottom-right → green "GREEN · south". Draw a 120px circle in the center in that color, a small text label near the bottom showing the current zone name, and two faint cream crosshair lines dividing the canvas into quadrants.

5. PLAY & CONNECT (Section 04)
Single vertical column (no split dark panel — everything must stay in the hanji palette).

First, a responsive row of 6 "hobby chips" (flex-wrap, ~210px min width each): Teaching Practice, Calligraphy, Folk Dance, My Two Sisters, Reading & Poetry, Volunteering. Each chip has a small circular icon badge (using a single Chinese/Hanja character like 教, 筆, 舞, 家, 書, 友 on a colored background cycling through the accent palette), a Song-Myung title, and a paragraph (3–4 sentences) connecting the hobby back to teaching or coding in some genuine, specific way — not generic filler. Make each chip clickable to toggle an "open/expanded" state (start the first one open by default, using a max-height CSS transition).

Then, below the hobbies, a game panel titled around an ink-brush TIGER runner game (NOT a dark-themed UI — keep it in the paper/cream palette). Build this as an actual playable HTML5 Canvas game (700×200 canvas):
  - The player character is a tiger, drawn entirely with Canvas 2D drawing primitives (arcs, ellipses, lines) in gold fill with ink outlines and ink stripe marks, simple triangular/round ears, a small red eye dot, a curved tail, and two legs that animate with a sine-wave bob while running.
  - Obstacles alternate randomly between two types — a jade-green bamboo stalk with ink cross-hatch joints, and a dark rounded rock — spawning from the right edge at randomized intervals and moving left at a speed that gradually increases over time.
  - Tap/click the canvas OR press the spacebar to make the tiger jump (simple gravity + velocity physics: on jump set a negative vertical velocity, apply gravity each frame, clamp to ground level).
  - AABB collision detection between the tiger and obstacles; on collision, stop the game loop, record best score (in localStorage-free in-memory variable, not persisted), and show a paper-toned overlay with "Caught! 잡혔다 🐯" plus score and a "tap to try again" prompt.
  - Score increments continuously while running and is displayed live, along with a "best score this session" value.
  - Show a starting overlay ("Tap to start" / "space / tap to jump") before the first play.
  - Keep colors restricted to the site's own palette variables — ink, gold, jade, red, cream — no bright green/red game-UI colors, no emoji-heavy UI, no black game background.

Then, still inside this section, add a "Behind the Scenes" callout box (left-bordered in red) written in first person, explaining that the entire page — layout, colors, the tiger game, everything — started as a written prompt to Claude, that she gave it her real facts and her real Lesson 1–3 code and then iterated over several rounds of feedback ("make the game simpler," "less dark, more paper," "I want a tiger, not a doll"), and that this iterative back-and-forth is itself the workshop's "AI as a coding partner" idea — Claude handles syntax, she decides what the page says.

6. FOOTER
A short closing line ("Thanks for unrolling all the way to the end."), a note to fellow students reading this as a template telling them to copy the structure but swap in their own name/facts/Lesson 1–3 sketches, and a small monospace stamp-line credit: "MADE WITH P5.JS & CLAUDE — JDPU CODING WORKSHOP, LESSON 4".

=== TECHNICAL REQUIREMENTS ===
- Single HTML file. Inline <style> and inline <script> at the bottom of <body>. No external JS frameworks.
- Load p5.js from a CDN (cdnjs) and use INSTANCE MODE (`new p5(sketch => {...}, 'containerId')`) for every embedded sketch so multiple canvases can coexist on one page without conflicts.
- Load the three Google Fonts (Song Myung, Noto Serif KR, Space Mono) via a <link> tag.
- Fully responsive: two-column layouts collapse to a single column under ~800–900px; the fixed scroll-mount rule hides under 700px; hobby chips and gallery cards wrap naturally.
- Use CSS custom properties (the --paper/--ink/etc. variables defined above) throughout — do not hardcode colors outside that palette.
- Add code comments in the JS marking each major behavior (reveal-on-scroll, each p5 sketch, hobby toggle, tiger game physics/rendering/collision) so a beginner reading the source can follow along.
- Double-check all JS string literals for quote-escaping — do not mix escaped/unescaped apostrophes inside single-quoted strings (prefer double quotes for any string containing an apostrophe).
- The whole thing should feel dense/complete for a teaching example — err on the side of more real content (more fact rows, fuller hobby paragraphs, the concept/culture notes, the code snippets, the timeline, the behind-the-scenes note) rather than sparse placeholder text, EXCEPT for the About Me photo, which must remain an honest placeholder, not a generated or illustrated face.

Output the complete HTML file, ready to save and open directly in a browser.
