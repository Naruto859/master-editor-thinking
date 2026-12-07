# master-editor-thinking

**A universal, medium-agnostic creative-direction skill for AI editing agents — how to *decide*, never what to *copy*.**

Most editing "styles" fail because they hand an agent a fixed look: a palette, a card shape, a tempo. This skill does the opposite. It encodes the **decision framework** a strong senior editor uses — hierarchy, eye-path, pacing intention, value structure, seam physics — while explicitly leaving every colour, shape, material and tempo **unlocked** so the output fits the story at hand.

It works equally for **9:16 Shorts**, **16:9 long-form**, **2D motion graphics**, **anime**, and **3D / Blender** pipelines, because nothing in it depends on a specific engine, renderer, or host machine.

---

## Why it exists

An AI editor with no doctrine produces the same generic output forever: safe dark cards, one accent colour, a whoosh between every beat, and a frozen portrait when it runs out of ideas.

An AI editor with *too much* doctrine produces something worse — a house style applied to every topic. This skill is deliberately built between those two failures:

- **Strong on method** — structure, hierarchy, motion physics, audio discipline, QA gates.
- **Zero on aesthetic lock-in** — no mandated palette, no mandated shape language, no mandated tempo.
- **Portable by construction** — no absolute paths, no host names, no personal references. Drop it into any agent and it behaves the same.

---

## What's inside

| Section | Purpose |
|---|---|
| 1. Priority Stack | Walter Murch's hierarchy of editorial decisions (emotion → story → rhythm → eye-trace → 2D plane → 3D space) |
| 2. 5-Stage Autonomous Workflow | Source audit → blueprint → stills → devil's-advocate self-argument → render |
| 3. 7-Style Visual Spectrum | Choose the visual world dynamically from topic, speaker energy and footage |
| 4. Camera, Framing & Spatial Energy | Push-ins, micro-drift, split-screen / curved speaker-box + live motion canvas |
| 5. Cut Grammar, Lighting & Seam Bridge | How cuts are bridged so nothing reads like a slide change |
| 6. Speed-Graph Physics, 3-Layer Depth, Motion Blur | Weight and mass in motion, not linear keyframes |
| 7. Format-Aware Typography & Behind-Subject Depth | Captions and hero words that are actually readable on a phone |
| 8. Colour Grading & Narrative Mood Shifts | Grade as storytelling, not as a filter |
| 9. Source-Aware Audio & Peak-Synced SFX | Respect existing music, keep voice studio-clean, land peaks on frames |
| 10. Editorial Blueprint Format | The required pre-render JSON plan, including `design_system` and `signature_moment` |
| 11. Checkpoint Discipline | Shot-by-shot execution with human-reviewable checkpoints |
| 12. Pre-Render Self-Audit | 8-point final gate before a single frame is rendered |
| Universal Creative Director Lenses | Hierarchy & eye-path, grayscale value check, unlocked colour harmony, unlocked shape/type, format-aware pacing, audio atmosphere |
| 13. Permanent Craft Gates | Six non-negotiable method gates that override convenience |

### The Universal Creative Director Lenses

1. **Visual Hierarchy, Eye-Path & Negative Space** — a deliberate 1st → 2nd → 3rd read on every key frame; negative space is what makes a frame feel expensive.
2. **Grayscale Value Check & Zero Color-Buzzing** — if the frame dies in black-and-white, the design failed in colour too.
3. **Unlocked Colour Harmony, HSB Mood & Surface Craft** — monochromatic, analogous, complementary, split-complementary, triadic or duotone, balanced with `60-30-10`; colour weight grounded, brighter tones floating.
4. **Unlocked Shape, Form & Typography Voice** — shapes and type are emotional signals, not templates.
5. **Format-Aware Pacing, Weight, Rhythm & Intention** — snap entry + living hold for short-form; deliberate build + breathing pauses for long-form and cinematic work.
6. **Audio Atmosphere & One Unforgettable Moment** — a clean mix with one rewind-worthy signature idea beats thirty generic effects.

### The Permanent Craft Gates

1. **Stage-wise skill loading** — load only what each checkpoint needs, so context stays lean without losing quality.
2. **No static Python `PIL`/`ImageDraw` graphic slides** — real animated composition, not painted frames.
3. **No face-stretch / aspect-ratio lock** — exact crop geometry, verified on stills.
4. **No silent fallback** — if the native renderer fails, fix the cause or report the exact error; never ship a degraded compositor silently.
5. **Mandatory post-render frame QA** — 1-fps contact sheet, zero blank frames, every planned effect visible in final pixels.
6. **Mobile-first clarity and an instant 0–1s hook** — bold readable captions from frame one.

---

## Installation

The skill is a single `SKILL.md` file with YAML frontmatter. Copy it into your agent's skill directory:

```bash
git clone https://github.com/Naruto859/master-editor-thinking.git
cp master-editor-thinking/SKILL.md ~/.hermes/skills/master-editor-thinking/SKILL.md
```

Any agent framework that reads a `SKILL.md` (Hermes, Claude-style skill loaders, custom prompt libraries) can consume it directly. For frameworks without a skill loader, paste the body into your system prompt — the file is self-contained and has no external dependencies.

---

## How to use it

1. **Feed it the source.** Verbatim transcript, footage notes, target format, and any existing music.
2. **Let it write a Checkpoint 1 blueprint** — visual world, design system, beat table, `signature_moment`.
3. **Review the stills before the render.** Cheap to fix here, expensive to fix later.
4. **Render with your own engine** — HTML/CSS/GSAP in a headless browser, Blender, AE, Remotion, anything.
5. **Run the frame QA.** Contact sheet, blank-frame check, effect verification.

The skill deliberately never names a proprietary renderer or a fixed machine path, so the same doctrine drives whatever toolchain you already have.

---

## Design principles

- **Dynamic over prescriptive.** Every aesthetic is a choice to be justified by the story, not a default.
- **Method is fixed, style is free.** Gates protect *how* work is made; they never dictate *what* it looks like.
- **Verification beats optimism.** No frame is "done" until it has been looked at in the actual rendered pixels.
- **Portable by default.** No secrets, no host paths, no personal references — the file works unchanged on any machine.

---

## Repository layout

```
master-editor-thinking/
├── SKILL.md      # the complete skill (frontmatter + doctrine)
├── README.md     # this file
└── LICENSE
```

---

## License

MIT — see [LICENSE](LICENSE).

## Author

**Samiran Das** ([@Naruto859](https://github.com/Naruto859))
