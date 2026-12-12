# Skills

Reusable [Agent Skills](https://agentskills.io/specification) for practical creative work.

- [human-ui](#human-ui): take the AI tells out of an interface without losing its personality
- [make-video](#make-video): edit photos, footage and music into a finished film

## human-ui

Remove the tells that make an interface look AI-generated, and keep everything that gives it character. Based on [LLM UI Smells](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) and the discussion under it. The skill is a light editing pass, not a redesign: the palette, typefaces, layout and voice stay; the eyebrow labels, pulsing dots, invented telemetry, decorative monospace and sales filler go. It ends by listing each change and reverting any that doesn't fix a named tell.

Install with the [skills CLI](https://skills.sh/docs/cli):

```sh
npx skills add alextyhwang/skills --skill human-ui --global
```

Example:

> Use $human-ui on our billing settings page. Keep the look; clean out the AI tells.

### Before and after

We asked Opus 5.5 with no skills for "a stunning, modern, futuristic landing page" for a bookkeeping app, then ran human-ui over the result. The dark palette, the lime accent, the italic serif and the product shot all stay. What goes: six animations that loop forever, a fake "Live sync" chip, cards that bob, an endlessly scrolling logo wall, an eyebrow on every section, an icon on every card, "All systems normal" in the footer, and count-up stats that rendered broken.

![A futuristic landing page before and after one human-ui pass](docs/human-ui/cleanup.png)

### It keeps what is good

We ran the same pass on three more generated pages: a landing page, an operations dashboard and a settings page. It kept the dashboard's revenue chart and roast timeline, the Fraunces and Instrument Serif headings, and every palette. It removed only named tells, and each change is listed with the tell it fixed.

![Three generated pages before and after a human-ui pass](docs/human-ui/comparison.png)

Across the four pages:

| | Before | After |
| --- | ---: | ---: |
| Animations that loop forever | 8 | 0 |
| Section eyebrows | 11 | 1 (kept on purpose) |
| Typefaces changed | | 0 |
| Charts removed | | 0 |

Every page is in [docs/human-ui/examples](docs/human-ui/examples), including a page generated from scratch with the skill.

An earlier version of the skill went too far. It flattened pages to white and a neutral sans, so it now spells out what to keep as clearly as what to remove.

Entry point: [skills/human-ui/SKILL.md](skills/human-ui/SKILL.md).

## make-video

Edit photos or footage and music into a finished montage, travel film, or reference-inspired sequence. Covers shot selection, musical pacing, photo motion, Resolve, stabilization, restrained grading, HDR verification, and resumable delivery.

Install with the [skills CLI](https://skills.sh/docs/cli):

```sh
npx skills add alextyhwang/skills --skill make-video --global
```

Or select agents explicitly:

```sh
npx skills add alextyhwang/skills --skill make-video --global --agent codex claude-code
```

Example:

> Use $make-video with these photos and this music. Make a 30-second landscape film with a quiet opening, gentle motion, and a resolved musical ending. Export an SDR MP4 and keep the editable timing manifest.

Supply media, music, and any reference/delivery preferences. Automatic discovery and explicit invocation are supported. Instructions are editor-independent; the bundled still-image renderer requires Python, Pillow, FFmpeg, and ffprobe and supports SDR output. HDR and complex footage use a separately verified finishing pipeline.

Entry point: [skills/make-video/SKILL.md](skills/make-video/SKILL.md).
