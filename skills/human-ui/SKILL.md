---
name: human-ui
description: Design, build, and review web interfaces that feel intentional, useful, and specific to their product instead of generic AI-generated UI. Use when creating or revising pages, dashboards, forms, components, design systems, visual language, interaction copy, or when asked to remove AI slop from a UI.
---

# Human UI

Build interfaces with a point of view and a job to do. Aim for a product that
helps people understand where they are, what matters, and what to do next.

The governing rule is simple.

> Every visible choice must earn its place by serving the user, the product, or
> the information hierarchy.

If a choice exists mainly to announce that the maker knows how to add it,
remove it.

## Use this skill as a workflow

Do not one-shot a complete interface and call the result finished. Work in
small, inspectable passes.

1. **Inspect before asking.** Read the repository instructions, package files,
   existing routes, components, styles, assets, screenshots, and content. Infer
   the framework, current design system, and constraints from the project before
   asking the user to repeat information that is already available.
2. **Name the job.** State the primary user, the task they came to complete,
   the information they need, and the next action the interface should make
   obvious. Identify loading, empty, error, disabled, success, and permission
   states before styling the happy path.
3. **Choose a design direction.** Establish a small visual language that fits
   the product and its domain. Record the decisions for type, color, spacing,
   shape, composition, iconography, imagery, and motion. A design system should
   grow from a coherent screen and a real use case.
4. **Build the smallest useful slice.** Start with the primary task and its
   important states. Make the main workspace dominant. Add secondary details
   only when they support the task.
5. **Render and review.** Inspect the result at the target viewport sizes and
   with realistic content. Review every element, label, border, animation, and
   state. Make a keep, change, or remove decision for each one.
6. **Iterate deliberately.** Fix hierarchy and comprehension before polish.
   Serious interfaces need several design passes. A quick first pass is useful
   as a starting point. Treat later review as part of the design.
7. **Verify the actual work.** Test keyboard use, focus, contrast, responsive
   behavior, long labels, empty data, errors, and reduced motion. A beautiful
   screenshot becomes successful product work when it helps a person complete
   the task.

## Establish a point of view

Use evidence from the product instead of assembling a fashionable bundle of
defaults.

- Look at the product's content, audience, physical context, history, brand
  materials, and existing touchpoints.
- Use references from outside ordinary SaaS galleries when useful. Editorial
  design, maps, packaging, signage, tools, archives, museums, and local visual
  culture can provide a more specific direction than another dashboard.
- If the user has supplied a sketch, screenshot, reference site, or existing
  page, treat it as design evidence. Match its intent and improve it rather
  than replacing it with a generic template.
- If the product has no direction, propose two or three concise directions with
  their trade-offs. Choose one before building a large component library.
- Do not confuse personality with decoration. Personality comes from specific,
  consistent choices in composition, typography, voice, imagery, and behavior.
- Do not manufacture imperfection. A useful irregularity can create character,
  while broken alignment, accidental contrast, and unreliable controls are just
  defects.

## Layout and hierarchy

- Make the primary workspace, content, or decision visibly dominant.
- Use type scale, spacing, alignment, grouping, and contrast before adding
  borders, shadows, gradients, or containers.
- Let whitespace separate things that are already related. Use a divider or a
  container when it clarifies a real boundary.
- Prefer an intentional composition over a rigid grid of equal boxes. Vary
  density and rhythm when the content has different levels of importance.
- Use cards for a meaningful grouping, preview, or independent action. Do not
  put a card inside a card inside another card because the layout feels empty.
- Do not use decorative tabs, notches, pills, or floating labels to make a
  normal rectangle look designed.
- Keep navigation, page title, primary action, and current status easy to find.
- Treat responsive layouts as a change in hierarchy. A narrow viewport needs
  its own priorities rather than a desktop layout squeezed into one column.

## Color, type, and surfaces

- Choose color for hierarchy, meaning, and brand. Start with useful neutrals
  and one or two deliberate accents instead of reaching for a default palette.
- Do not use purple, indigo, or an aurora gradient merely because it signals
  modern software. A flat color is often clearer and more confident.
- Do not use dark mode, warm cream, terracotta, sage, editorial serif, and
  monospace as a ready-made "tasteful" package. Those choices can be right for
  a product and still be wrong as a reflex.
- Use gradients, blur, glow, and glass surfaces only when they communicate a
  state, establish depth, or support the product's material language. Remove
  them when they only fill space.
- Select type for reading conditions, content, and voice. Use a display face
  only when it improves hierarchy or identity. Do not pair a fashionable serif
  with a technical mono face as a substitute for a design direction.
- Keep type sizes, line lengths, weights, and contrast comfortable at real
  content lengths. Test with labels that are longer than the example copy.

## Icons and visual assets

- Use a consistent, established icon library with a coherent stroke or fill
  style. Choose an icon because it clarifies an action or object.
- Do not use emoji in headings, navigation, buttons, status labels, or product
  chrome.
- Do not use ASCII arrows, characters, or punctuation as improvised icons.
- Do not draw replacement SVG logos or brand marks when a verified brand asset
  or icon library exists.
- Do not add an icon to every label. A text label that is already clear does not
  become more useful with a decorative glyph.
- Treat imagery as part of the product's identity. Use real, relevant assets or
  a deliberate image treatment instead of generic stock imagery and abstract
  blobs.

## Motion and interaction

Apply the motivated-move rule. An animation, transition, or parallax effect
should explain a change, preserve spatial context, reveal hierarchy, or guide
attention to an important action.

- Animate state changes, progress, loading, insertion, removal, and navigation
  when motion makes the change easier to understand.
- Keep hover states quiet and useful. A hover effect should expose affordance,
  not perform for the viewer.
- Do not add scroll parallax, animated gradient borders, pulsing dots, glow, or
  bouncing objects because a static screen feels plain.
- Never animate a status that is normal and perpetual. Reserve motion for an
  actual in-flight process or a meaningful change.
- Respect `prefers-reduced-motion` and keep the interface usable with motion
  disabled.

## Status, badges, and telemetry

Status UI should answer a question the user has right now.

- Show exceptional, dynamic, or consequential states such as disconnected,
  failed, syncing, blocked, expiring, or waiting for action.
- Hide status labels for normal conditions that are already obvious from the
  page. A static profile does not need an `ACTIVE` badge. A healthy internal
  page does not need `VERIFIED` or `SYSTEM READY` decoration.
- Do not invent fake live data, activity dots, confidence scores, completion
  percentages, or telemetry to make a screen feel operational.
- Use exact progress and remaining work when a process is genuinely running.
- Make errors actionable. Tell the user what happened, what remains safe, and
  what they can do next.

## Copy that belongs to the user

Write for the person's task. Keep implementation prompts out of the voice.

- Use plain nouns and verbs. Prefer `Projects`, `Open tasks`, `Assign`,
  `Import`, and `Save` over a slogan around the same action.
- Remove sales language such as `elevate`, `supercharge`, `unleash`,
  `streamline`, `empower`, `unlock`, `transform`, `seamless`, `intuitive`, and
  `next-generation` unless the user has a concrete reason to see the word.
- Remove empty formulas such as "This is more than a dashboard" and
  "Experience the power of".
- Do not leak the prompt, framework, architecture, build tool, test fixture,
  database field, or internal implementation into user-facing copy.
- Do not tell users that an internal utility is "built with React" or that a
  normal upload is "processed client-side" unless that fact changes their
  decision or addresses a real concern.
- Label controls with the action or object. Do not make a disabled control read
  like an instruction such as `Select items to import`. Explain the missing
  requirement nearby when the explanation is needed.
- Do not repeat a button label in a sentence beside the button. The control and
  its surrounding context should make the action clear.
- Do not use a friendly greeting or a motivational slogan where a useful page
  title would be better.
- Read every string from the user's perspective. If it does not help them
  understand, decide, or act, delete or rewrite it.

## Common smells to remove

Use this list during implementation and review.

| Smell | What to do instead |
| --- | --- |
| Monospace uppercase eyebrow above every heading | Use a clear heading. Reserve small technical labels for real serial numbers, terminal output, or necessary metadata. |
| Numbering sections that have no meaningful order | Let hierarchy come from content and layout. |
| Pulsing green or blue dot on a static page | Show a state only when it is dynamic or requires attention. |
| Default purple button, aurora blob, or 135-degree gradient | Choose a grounded palette and use a solid accent when it is sufficient. |
| Twelve identical rounded cards in a grid | Give the primary content room. Use spacing, type, and a small number of meaningful groups. |
| Card inside card inside card | Remove a container or separate the groups with whitespace and a rule. |
| Emoji or decorative icon on every heading | Use text or one purposeful icon from a consistent library. |
| Backend language in user copy | Translate internal state into the user's task and next action. |
| Startup-style promises on a utility screen | State what the person can do in direct language. |
| Glassmorphism, blur, glow, and gradient used as atmosphere | Use a material effect only when it has a product or interaction purpose. |
| Dark mode as an automatic signal of sophistication | Choose light or dark from context, readability, and product needs. |
| Homemade SVG logo, ASCII arrow, or arbitrary glyph | Use a verified asset or a maintained icon set. |
| Decorative hover choreography | Keep interaction feedback fast, restrained, and informative. |
| Fake charts, live counters, or activity feeds | Show real data or omit the element. |
| A design system imposed before any real screen exists | Establish the direction on a representative task, then extract reusable rules. |

## Review every pass

After each meaningful change, ask these questions and fix the highest-value
problem first.

### Purpose

- Can a new user say what this screen is for within a few seconds?
- Is the primary action obvious without a tour or a slogan?
- Does the layout help the user make the decision or complete the task?
- Would this element still exist if a person had to code it by hand?

### Hierarchy

- Does the visual weight match the importance of the content?
- Is anything competing with the primary workspace or action?
- Can spacing and typography replace a border, badge, or card?
- Are repeated components genuinely equivalent, or merely convenient to render?

### Voice

- Is every label literal, concise, and written for the user?
- Did any prompt context, implementation detail, or database vocabulary leak into
  the interface?
- Did any marketing phrase appear because the screen lacked a clear explanation?

### States and access

- Does the screen handle loading, empty, error, disabled, success, and partial
  data states without decorative filler?
- Are controls understandable with a keyboard and visible focus?
- Do contrast, target size, labels, and announcements support assistive
  technology?
- Does it remain clear with long content, zoom, narrow widths, and reduced
  motion?

### Visual character

- Could this design belong to any random SaaS template, or does it reflect this
  product and its domain?
- Is the design direction coherent across the page and the shared components?
- Did any trend bundle sneak in as a shortcut for making the page feel finished?
- Is the interface calm where it should be calm and expressive where expression
  helps the product communicate?

## Working with approval and ambiguity

- Inspect files, tools, and existing pages before asking the user for facts that
  can be discovered locally.
- When the request is vague, make the smallest reversible assumption and state
  it. Ask only for a choice that materially changes the design direction.
- A vague approval such as "sounds good" is not permission to publish, send,
  purchase, or perform another consequential external action. Request a clear
  approval for that specific action.
- Keep design review separate from implementation review. A page can compile,
  look polished, and still fail the user's task.

## Definition of done

The interface is ready when the primary task is clear, the visual language is
specific to the product, the copy speaks to the user, all important states are
handled, interaction feedback is purposeful, and every remaining flourish has a
reason to exist. If removing an element makes the screen clearer, remove it.

Human character comes from judgment, relevance, and iteration. Decoration alone
cannot create it.

## Further reading

- [LLM UI Smells](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb)
- [Web Personality](https://ishadeed.com/article/web-personality/)
