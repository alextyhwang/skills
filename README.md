# Skills

Reusable [Agent Skills](https://agentskills.io/specification) for practical creative work.

- [human-ui](#human-ui): build interfaces that look like a person chose every part of them
- [make-video](#make-video): edit photos, footage and music into a finished film

## human-ui

Build and review web interfaces that fit their product instead of looking like every other AI-generated page. The skill turns [LLM UI Smells](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) and the discussion under it into a working method: name the user's job, pick a direction from the product's own domain, build a small slice, render it, and decide keep, change or remove for every element before calling it done.

Install with the [skills CLI](https://skills.sh/docs/cli):

```sh
npx skills add alextyhwang/skills --skill human-ui --global
```

Example:

> Use $human-ui to redesign our billing settings page. Keep the existing components and tokens.

### Does it change anything?

We gave Opus 5.5 three ordinary briefs (a landing page, an operations dashboard and a settings page) and ran each twice with the same prompt, model and tools. One run read the skill first; the other didn't.

![Six generated pages: without the skill on the left, with human-ui on the right](docs/human-ui/comparison.png)

Counted in the generated CSS across the three pages:

| | Without | With human-ui |
| --- | ---: | ---: |
| Uppercase label styles | 14 | 0 |
| Monospace or serif display fonts | 4 | 0 |
| Looping pulse animations | 2 | 0 |
| Gradients and backdrop blur | 4 | 0 |

The model is already capable without help. The skill removes the reflexes and pushes the page toward the task: a transaction that needs a category, a "Needs attention" list with the next step, a warning only where a connection actually expired. All six pages are in [docs/human-ui/examples](docs/human-ui/examples).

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
