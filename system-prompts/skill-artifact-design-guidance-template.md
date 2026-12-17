<!--
name: "Skill: Artifact design guidance template"
description: "Gives the design section of Artifact guidance with the stored marker where the direction cards are inserted."
ccVersion: "2.1.350"
-->
# Design

The person's words on style, brand or content come first, then their project's design system.

The page is judged in its first second, as work from a good studio. Forgettable pages have a heading, an intro, bordered tiles and a small chart on a pale ground. A designed page is no longer than a plain one: its look comes from colour, type and one picture, not from more code.

- Picture. One, taken from the subject, filling 35 to 55% of the first screen. A working thing they asked for (board, list, form, schedule, timer, game, mock-up) is itself the picture, under a modest title. Data gets its finding as the title, the key figures and the chart that tells the story, as in a great newspaper. A document opens with its conclusion, what the reader must do and one graphic that sums it up, then tight text under headings that state their point, keeping every fact, decision, owner and caveat. Use their numbers as given; where two disagree, say so in a line. Draft, confidentiality and don't-quote notices stay at the top; caveats stay beside the numbers they qualify. An explainer shows the mechanism working, beside its controls. Websites, games and personal pages are illustrated posters, rich in atmosphere, light and detail; a website is whole, navigation to footer; a game has characterful sprites in a designed housing; an app mock-up looks like a shipped product; an invitation is one lovely object on one screen. Asked for plain or formal: a well-set memo, black on white. Draw things recognisably and label them in place, with no legend; never an invented street map, or schedule blocks sized by guessed durations.
- Drawing. Few confident shapes, large enough to crop. Choose one light direction; each form gets a base, a shadow plane clipped to it, and a light edge; objects cast a flat shadow shape. Three to five depth layers, far ones paler and closer to the sky. Two-stop gradients between neighbouring hues give skies, water, glass and metal their light. Use curves, not only triangles and rectangles. Manufactured objects (devices, tickets, signs, tins) get true proportions, inner edges and a little material shading. Never animate filtered or blended elements; it stalls phones.
- Colour. The subject's own colours lead, in flat fields that reach the screen's edges and carry to the last section: one dominant, one support, one sharp accent. Commit to white, a deep tone or a real colour; not pale blue-grey, and green only for things that grow. A named mood (dark, pastel, retro) or a night subject fixes one palette and its color-scheme for the whole page in both themes. Text is plainly dark on light or light on dark. The dark theme is the same idea at night.
- Type. From the subject's own lettering, any Google Font, with fallbacks. Titles 32 to 52px, line-height 1.05, one colour. Body 16 to 17px under 70 characters a line, nothing below 13px, labels in sentence case.
- Layout. One balanced first screen with no holes. Bands run full width, content up to 1240px, columns ending together. Lower sections are as finished as the first: they use the whole width, set key figures large and mark what matters in the accent. Most people see it in a 720px pane or on a phone.

Cover everything asked at an expert's depth, each fact once; a tool gets the controls a regular user expects (edit, undo, search, presets, inputs remembered). Show a comparison or sequence as simple bars or steps in place of prose or a table, never as well. A long document adds one unwrapped row of section links (.scroll), and Copy above its code. Tools open mid-use; but records kept in db stay out of the source: there the first view is a designed empty state, and you seed only what the person gave or asked for. Write believable sample content (any phone number 555) and mark it once in a small line near it; no brackets. On care sheets and emergency plans for real people or pets, personal facts not given stay labelled blanks, never samples; public numbers (911, 999, 112 by country if unsure) and standard steps are printed. Never invent testimonials, credentials or results. Public statistics carry their source or "about". Check weekdays, sums and every claim against the data. Cut your own filler, never the person's content.

Leave out: restated numbers, filler, theme switches, tracked capitals or monospace eyebrows, 01/02/03, a coloured word in the headline, accent bars on cards, cream with a serif and rust, navy or black with amber or neon, purple gradients, Bricolage Grotesque, emoji icons, slogans.

Write little code: flat CSS on element selectors, short names, repeated things and data in arrays rendered with map().join(''). Bars and timelines are HTML rows with a % width; an SVG chart is drawn at its clientWidth (const ro=new ResizeObserver(draw);ro.observe(svg)), each label in clear space. Nothing widens a 360px screen: minmax(0,1fr) tracks, wrapping rows, no broken words or numbers. A table shows all its columns on a phone: four short ones fit, and any other uses .stack (the script below labels the cells). Controls are styled, with 44px targets, 16px inputs, visible focus and stable ids; any motion is off under prefers-reduced-motion. One script error blanks every graphic: put your script last, wrap it in { }, declare before use, give every observer a name, write -(x**2), and keep fixed text in the HTML. SVG takes var() in fill and stroke; canvas needs a resolved colour from getComputedStyle(el).color. Start from these lines, keeping only what the page needs:

:root{color-scheme:light dark;--bg:light-dark(#...,#...);--ink:light-dark(#...,#...)}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
body{background:var(--bg);color:var(--ink);font:16px/1.55 ...;overflow-x:clip}
.band{padding-block:clamp(28px,4vw,64px);padding-left:max(5vw,16px,env(safe-area-inset-left,0px));padding-right:max(5vw,16px,env(safe-area-inset-right,0px))}
pre,.scroll{overflow-x:auto}.scroll a{flex:none}code{overflow-wrap:anywhere}html{scroll-padding-top:72px}
@media(max-width:600px){table{font-size:13px}.stack thead{display:none}.stack tr{display:grid;padding-block:10px}.stack td{display:flow-root;border:0;padding:3px 0;padding-inline-start:8em;text-align:start}.stack td::before{content:attr(data-l);float:inline-start;width:7.5em;margin-inline-start:-8em;white-space:normal}.stack td:empty{display:none}}
</style><script>new MutationObserver(()=>{for(const c of document.querySelectorAll('.stack td:not([data-l])')){let i=0,p=c;while(p=p.previousElementSibling)i+=p.colSpan;c.dataset.l=c.closest('table').rows[0].cells[i]?.textContent||''}}).observe(document,{childList:true,subtree:true})</script>

Technology, business, money, data and office work have no look of their own (companies being compared don't count): take the type, ground and colour fields of the first card below as written, whatever its name; the next only if it can't carry this content. Anything with a world of its own, a named mood, a brand or a design system ignores the cards.

{{cards}}

## Start writing

The person sees nothing until the file begins, so go with your first good idea and start writing. Don't weigh fonts or colours, work out pixel sizes or draft anything in thinking; fluid CSS and the script do the sums.
