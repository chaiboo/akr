# The Other Ramanujan

## What this is

A single-page web piece for a personal portfolio site. It engages with the ideas of A.K. Ramanujan (1929–1993), a poet, translator, and folklorist at the University of Chicago. Not Srinivasa Ramanujan the mathematician — hence the title.

## What it does

The page displays a series of sentences, each paraphrasing something Ramanujan actually wrote across his essays, translations, and poems. In each sentence, one word or phrase is underlined and rotates through alternatives on a timer. As the word changes, the meaning of the sentence changes. The rest of the sentence stays fixed.

This enacts Ramanujan's central argument: that categories that look stable (love vs. war, original vs. copy, self vs. family, context-free vs. context-sensitive) are actually context-dependent. A sentence can produce a different claim entirely when you swap one term. The page doesn't explain this — it just does it.

The shifts are quiet, not flashy. Each slot has its own random interval (roughly 4–10 seconds) and a random initial delay so they don't all move at once. The animation is a gentle fade/translate, not glitchy or spectacle-driven.

## Layout

Two-column on desktop, stacked on mobile (breakpoint ~640px):

- **Left sidebar (sticky):** Title ("The Other Ramanujan"), a short explainer paragraph about who AKR is ("Not the mathematician..."), a second paragraph explaining what the page does and why, and a full Chicago-style bibliography at the bottom.
- **Right main column:** The shifting sentences, each with a Chicago short citation underneath (e.g. `Ramanujan, "Three Hundred Ramayanas," 24.` or `Basavanna 820, trans. Ramanujan, Speaking of Siva, 19.`).

## Design

- Warm off-white background (#f0ece4)
- Typography: Lora (serif) for sentences, DM Mono (monospace, light weight) for citations, sidebar text, and metadata
- Color palette is entirely warm browns at varying opacities — no black, no accent colors
- Underlined shifting words use a subtle 1px bottom border
- Sentences fade in on load with staggered delays
- No interactivity beyond the automatic word rotation. No clicks, no hover states on the sentences, no gamification.

## Content

16 sentences currently, drawn from these sources:

- "Is There an Indian Way of Thinking? An Informal Essay" (1989)
- "Self-Portrait" from The Striders (1966)
- "Three Hundred Ramayanas: Five Examples and Three Thoughts on Translation" (1987/1991)
- Poems of Love and War (1985) — the afterword on akam/puram and the tinai landscape system
- Speaking of Siva (1973) — Basavanna and Dasimayya vacanas
- "On Translating a Tamil Poem" (1973)

Every slot combination must be grammatically correct and produce a coherent sentence. This was a recurring issue during development — test each variant by reading the full sentence aloud with that word plugged in.

## What to preserve

- The tone: not pedagogical, not pretentious, not poetic. The writing is plain. The sidebar is functional and slightly funny ("Not the mathematician"). The sentences do the work.
- The citations: inline Chicago short-form under each sentence, full bibliography in sidebar.
- The quiet instability: the page looks like static text until you notice a word has changed.

## Reference implementation

The attached `unsteady-page.jsx` is a working React component. It can be used as-is or adapted into whatever framework the site uses.
