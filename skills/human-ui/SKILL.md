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
3. **Finish the design.** Removing tells is half the job; a page with the
   noise taken out and nothing else changed still looks unfinished. Do the
   craft pass below so the result looks clearly better, not just emptier.
4. **Render and look again.** Compare the result with the direction you chose.
   It should be the same page, calmer and more confident.

**Working on a page that already exists?** Edit it in place. Keep every
typeface, brand color, chart, image, section and line of copy that is not a
tell. Spacing, surfaces and layout may change in the craft pass; the identity
may not. Someone who knows the original should recognise it instantly. In an existing product, its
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

- **Atmosphere stacked for its own sake:** aurora blobs, star fields, grids,
  noise, scan lines and glass all layered behind the same page, gradient text
  on every heading. When glow or gradient is the page's look, it is
  character: keep it, as one consistent treatment rather than five competing
  ones. Remove only the layers that add noise and nothing else.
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

## The craft pass

This is what a good designer does after the cleanup. It keeps the palette,
typefaces, charts and voice, and makes them look intentional.

- **Close the gaps you made.** If a removal leaves a hole, an empty card
  middle, a lonely corner or a half-empty row, re-flow the layout: shorten the
  card, move content up, widen what remains or let the main element take the
  space. Nothing should look like something used to be there.
- **One clear hierarchy.** Each view has one primary thing, set noticeably
  larger than everything else. Use three or four type sizes per component, not
  eight. Secondary text is clearly quieter, but still readable (4.5:1 for body
  text).
- **Consistent surfaces.** Pick one way to separate things: a fill, a 1px
  border or a soft shadow, not all three stacked. If the page's look is glow
  or gradient, keep it and apply it the same way everywhere, instead of
  stripping it to flat panels. Use one corner radius family and one spacing
  scale throughout.
- **Spend the accent color.** The accent goes on the primary action and the
  data that matters, not on every label, border and icon. When everything is
  highlighted, nothing is.
- **Align everything.** Shared edges, equal card heights in a row, numbers
  aligned on their baselines, consistent padding inside every card.
- **Fewer, larger things.** If two elements say the same thing, keep the
  better one. Give the remaining content room.
- **Quiet the busy parts.** On a dense page, every card, row and toolbar
  should read at a glance. Trim secondary chips, tags, sublines, counts and
  utility buttons until each item carries its main fact and at most one or two
  supporting details; move the rest behind a tap or drop it. Cleaner is the
  goal; the character stays in the type, color, imagery and voice.

Judge it side by side with the original: someone who sees both should pick
the new one without being told which is which.

## Do not overcorrect

Removing tells must not:

- move a warm, dark or colorful palette toward white and gray;
- strip the glow, gradient or texture that gives a page its mood, leaving
  flat panels where there was atmosphere;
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
