---
name: human-ui
description: Remove the tells that make a web interface look AI-generated while keeping its design direction and personality. Use when building or reviewing pages, dashboards, forms or components, or when asked to remove AI slop from a UI. It is a light editing pass, not a redesign or a minimalism pass.
---

# Human UI

AI-generated interfaces give themselves away in small, repeated ways: a
monospace label above every heading, a green dot pulsing on a page that never
changes, a slogan where a label should be. A person building the page by hand
would not have bothered with those. This skill removes them and leaves the rest
of the design alone.

## The rule: remove the tells, keep the character

The design direction is the thing to protect: palette, typefaces, composition,
imagery, density and voice. A serif headline with an italic word, a warm paper
background, a dark header bar, an illustrated hero, an unusual accent color, a
headline with a joke in it: these are personality, not smells. Keep them.

Change an element only when it matches a tell below **and** does nothing for the
user where it sits. After the change, the page should look like the same
designer made one better decision, not like a plainer designer took over.

If the page comes out blander than it would have been without this skill, you
overcorrected. Put the character back.

## How to use it

1. **Design as you normally would.** Commit to a direction that suits the
   product and its audience, and be bold where it helps. Do not start from
   "neutral and safe" to avoid smells; that is a smell of its own.
2. **Check every element against the tells.** For each match, ask whether it
   helps the user in this spot. If it does, keep it. If not, make the smallest
   fix: delete it, or do the same idea plainly in the page's existing style.
3. **Render and look again.** Compare the result with the direction you chose.
   It should be the same page with less noise.

**Working on a page that already exists?** Edit it in place. Keep every
typeface, color, chart, image, section and line of copy that is not a tell. The
result should read as a short diff, not a rewrite. In an existing product, its
design system and conventions win; inspect the repository, components and
screenshots before changing anything.

## Tells to fix

### Labels and layout

- **An eyebrow on every section.** Small uppercase, letter-spaced, often
  monospace labels above headings: `FEATURES`, `HOW IT WORKS`, `01 / PRICING`.
  Delete them, or keep one where it carries real information. A single
  deliberate kicker in the page's own type is fine.
- **Numbers on sections that have no order.** `01`, `02`, `03` on features or
  settings groups. Fine for real steps.
- **Cards inside cards,** or a grid of identical cards because a list was easy
  to render. Fine for genuinely parallel items such as pricing tiers.
- **Decoration on plain boxes:** notches, floating tabs, corner pills, a badge
  on every row.

### Status and data

- **Motion that never stops.** Pulsing or blinking dots, `Live` chips and
  shimmer on a page whose state is not changing. Show a still indicator, or
  nothing. Animate only work that is actually in progress.
- **Invented telemetry:** `All systems operational`, `99.99% uptime`,
  confidence scores, live visitor counters, `Synced 2 min ago` with no sync.
  Realistic sample data of the kind the product would show is fine.
- **Badges for the normal state:** `ACTIVE`, `VERIFIED`, `ONLINE` on things
  that are always active, verified or online. Flag the exceptions instead.

### Effects

- **Atmosphere for its own sake:** purple or indigo gradients, aurora blobs,
  glow, glassmorphism. Fine when it is the brand, or when it shows depth or
  state.
- **Choreography:** every section fading up on scroll, parallax, hover effects
  that move several things at once. Keep feedback quick and local.

### Type and icons

- **Monospace worn as a costume,** on labels and prose to look technical. Mono
  is fine for code, IDs, and figures in tables where alignment matters.
- **Emoji in product chrome:** headings, navigation, buttons, status labels.
- **Improvised icons:** ASCII arrows or symbols standing in for icons, mixed
  icon styles, home-drawn versions of real brand logos. Use one maintained
  icon set, and a maintained brand set such as Simple Icons for real logos.
  Never downgrade a logo or icon to initials or a blank tile; if you cannot
  load a real asset, keep what is there. Text arrows inside a sentence or link
  are fine.
- **An icon on every label** when the text is already clear.

### Copy

- **Sales filler:** supercharge, elevate, unlock, unleash, seamless, effortless,
  next-generation, "more than just a ___", "experience the power of".
- **Prompt and build leakage:** the framework, "built with React", "processed
  client-side", field names, test fixtures, notes to the developer.
- **Labels that are not labels:** a disabled button that reads like an
  instruction, a greeting where a page title belongs, a sentence that repeats
  the button beside it.

Voice is character. A specific, confident or funny headline is not a smell;
replace only empty phrasing. Do not rewrite a headline with a point of view
into a plain description of the product category.

## Do not overcorrect

Removing tells must not:

- move a warm, dark or colorful palette toward white and gray;
- change a typeface at all, unless it is monospace worn as a costume; a serif,
  script or display face that sets the tone stays;
- remove or simplify a chart, graph, illustration or product visual that
  shows real information, even when it is elaborate;
- flatten an interesting composition into stacked, equal sections;
- remove imagery, illustration or a product visual that shows what the thing
  does;
- trade a memorable headline for a safe one.

## Before you finish

- List each change this skill caused and the tell it fixed. Revert any change
  that does not map to a tell.
- Look at the page as a stranger would. Does it still have a recognisable
  look? Is anything left that only exists to look busy, technical or alive?
- Normal quality still applies: clear hierarchy, real empty and error states,
  keyboard use, focus, contrast, and reduced motion.

## Further reading

- [LLM UI Smells](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb)
- [Web Personality](https://ishadeed.com/article/web-personality/)
