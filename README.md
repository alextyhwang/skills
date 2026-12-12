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

### Does it change anything?

We gave Opus 5.5 three ordinary briefs (a landing page, an operations dashboard and a settings page) and ran each twice with the same prompt, model and tools. One run read the skill first; the other didn't.

![Six generated pages: without the skill on the left, with human-ui on the right](docs/human-ui/comparison.png)

Counted in the generated CSS across the three pages:

| | Without | With human-ui |
| --- | ---: | ---: |
| Uppercase label styles | 14 | 0 |
| Monospace font rules | 15 | 1 (invoice IDs) |
| Looping pulse animations | 2 | 0 |
| Gradients and backdrop blur | 4 | 0 |

The pages with the skill keep their own look: a Fraunces serif headline on warm paper for the bookkeeping app, an espresso bar and copper accents for the roastery, a forest-green rail with saffron for the team app. All six pages are in [docs/human-ui/examples](docs/human-ui/examples).

An earlier version of the skill went too far. It flattened every page to white and a neutral sans, so it now says what to keep as clearly as what to remove.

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
