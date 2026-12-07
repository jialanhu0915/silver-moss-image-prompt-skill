# silver-moss-image-prompt-skill

**English** · [简体中文](README_ZH.md)

A prompt-writing skill for [MOSS-Image](https://github.com/OpenMOSS/MOSS-Image). It turns an idea, a reference description or a Danbooru tag dump into a caption that preserves the brief and specifies the visual decisions that matter, plus a negative prompt and sampling settings.

Three style channels — **photoreal**, **anime**, **hybrid** (2D-in-3D, toon-shaded 3D, mixed media, split-style) — over a style-agnostic technique layer for camera, composition and aesthetics.

## What it is not

- Not an OpenMOSS project. It is a working method written against the official docs (see [NOTICE.md](NOTICE.md)).
- Not a template library. There is no one-click prompt generator here.
- Not an image generator. The optional Layout compiler validates and converts JSON drafts only; it uses the Python standard library and does not generate images.

## How it is organized

Skills are loaded when a task matches, so the structure decides what the model actually reads. Each layer holds one kind of knowledge:

| Layer | Directory | Contents | Loaded |
| :--- | :--- | :--- | :--- |
| Entry point | `SKILL.md` | drafting steps, worked patterns, output and checks | every time |
| Contract | `references/core/` | caption writing, sampling, negatives, in-image text, Layout | as the deliverable requires |
| Creative | `references/creative/` | mode choice, concept mechanisms, elimination checks, execution budget | when asked to develop a concept |
| Direction | `references/direction/` | composition type, subject scale, trade-offs, directing brief, poster layout | when framing or layout calls for decisions |
| Style | `references/styles/` | photoreal / anime / hybrid, each channel's own decisions only | one at a time |
| Craft | `references/craft/` | camera, composition, aesthetics — style-agnostic | looked up per entry |
| Diagnostics | `references/diagnostics/` | symptom tables, sources and evidence levels | when something breaks |

The entry point identifies the creative decisions delegated by the brief. Worked patterns help establish a sound scene, action and visual focus. With a well-developed concept, preserve its distinctive choices and refine a specific weakness in composition, lighting or visual hierarchy. Consult specialist references as needed. For Layout, derive elements and box positions from the chosen visual draft.

## What the same-seed tests show

Three same-seed comparisons at 1360×752, 25 steps, CFG 3.0, Euler + simple, and SLG off. Each uses one seed and the same community checkpoint. Each pair changes several details in the caption. Group A also compares the rewriter on and off. See the full [captions and observations](examples/ab-test.md).

**Photoreal lighting and colour.** With the rewriter off, the skill example shows the specified green canopy light, reflections on wet asphalt, blue-black street and warm shelves. The revision also changes the framing and replaces the act of buying coffee with a figure holding a cup. The effect of sentence order still needs a separate test.

| baseline | skill caption |
| :---: | :---: |
| ![baseline](imgs/a_base_off.png) | ![skill](imgs/a_skill_off.png) |

**Concept plus direction.** The baseline places a giant moon above the library. The revision moves the viewpoint into the reading room and adds a seated figure and desk lamps. The resulting image shows the window mullions crossing the moon, with blue moonlight and a warm desk lamp.

| baseline | skill caption |
| :---: | :---: |
| ![baseline](imgs/b_base_up.png) | ![skill](imgs/b_skill_up.png) |

**Full teahouse revision.** The revision shows newspaper columns, a lidded cup, a red tail light and a blurred railing at the bottom. The published images pair the short baseline with the full revision.

| baseline | skill caption |
| :---: | :---: |
| ![baseline](imgs/c_base_off.png) | ![skill](imgs/c_skill_off.png) |

The images let readers check which visual decisions appear in the outputs. Brief adherence, individual techniques, and aesthetic preference still need separate evaluation.


## Install

Drop the directory into an Agent Skills path. The directory name must match `name` in the frontmatter:

```text
<skills-dir>/silver-moss-image-prompt-skill/SKILL.md
```

Works with any client implementing the [Agent Skills specification](https://agentskills.io/specification). Alternatively, paste `SKILL.md` at the end of a system prompt and keep the rest as a reference manual.

## Layout

```text
SKILL.md                            routing, flow, self-check
DISCLAIMER.md / DISCLAIMER_EN.md    legal notice and user responsibility
references/
├── core/
│   ├── caption.md                  prose deliverable: word order, tags, length, language
│   ├── params.md                   sampling, two presets, resolution table
│   ├── negative.md                 layered negatives
│   ├── text-in-image.md            glyph-size estimation, vertical text, text polluting the subject
│   └── layout.md                   Layout JSON (experimental spatial control)
├── creative/
│   └── concept.md                  brief-first concept design: modes, intensity, mechanisms, budget
├── direction/
│   ├── compose.md                  composition decision: screen type, subject scale, conflict detection
│   ├── brief.md                    directing brief: six questions, 2–5 decision cap, task profiles
│   └── poster.md                   poster hierarchy, safe title zone, reading path, type-image relation
├── styles/
│   ├── photo.md                    photoreal: opening modules, shadow control, bone structure, stills
│   ├── anime.md                    anime: medium, format wrappers, finish, LoRA
│   └── hybrid.md                   hybrid: 2D-in-3D, toon 3D, mixed media, split-style
├── craft/
│   ├── camera.md                   focal length, shot size, angle, depth of field, frame ratio
│   ├── composition.md              layout, three depth layers, negative space, group shots, accidents
│   └── aesthetics.md               light positions, colour, technique, movements, materials, mood
└── diagnostics/
    ├── troubleshooting.md          symptom → cause → fix
    └── sources.md                  citations, evidence levels, rejected folklore
scripts/
├── UPSTREAM.md                       vendored compiler source and update procedure
└── vendor/openmoss/compile_prompt.py optional Layout draft compiler
examples/
├── photo.md                        two photoreal walkthroughs
├── anime.md                        two anime walkthroughs
├── creative.md                     four concept walkthroughs, incl. poster before/after
├── ab-test.md                      same-seed A/B: captions, parameters, observations
└── layout.md                       experimental JSON layout: source draft and compiled prompt
docs/decisions/                     decision records (ADR) and their index
imgs/                               same-seed output pairs referenced by the README
```

## Three design decisions

**Sampling presets are starting points.** Use **Q** for detail (SLG on, 50 steps, 1–2 MP) or **R** for quick iteration (SLG off, 16–30 steps, around 0.6 MP). Follow the supplied workflow when it specifies settings. Try preset-related prompt adjustments when the corresponding issue appears. Their independent effects are still untested.

**Only visible information.** The official captioning spec asks for composition, subjects, actions, setting, colours, lighting and artistic style, and for visible information only. Camera bodies, render engines, software names and artist IDs therefore do little on their own — write the visible result instead. The rule runs through every file.

**Evidence levels, stated up front.** Evidence is graded official, inferred, community, measured or unverified (`sources.md`). Tagged entries are mostly official or inferred; an untagged assertion is the author's unverified working practice, and anything that would need a controlled experiment is marked unverified rather than presented as fact. `sources.md` also lists the widely repeated claims this skill deliberately does not adopt.

## Known limits

- **Layout is experimental.** Use bounding boxes when placement, subject scale or reserved space is essential to the brief and the workflow accepts Layout JSON. The bundled compiler checks draft syntax and coordinates. Placement and text accuracy in generated images remain untested. See [Layout](references/core/layout.md) and [examples](examples/layout.md).
- **Rules are only partly tested.** One same-seed round exists (`examples/ab-test.md`, `sources.md` §五), with a single seed and one community weight; everything else in the technique layer still comes from general photography and illustration practice, and claims of the form "this works better on this model" stay marked unverified.
- **Sentence order still needs a dedicated comparison.** Try putting light first when lighting is central and the caption goes straight to the sampler. If the workflow rewrites the caption, check that its final text retains the important visual choices.
- **The creative layer is taste, not measurement.** Concept modes, mechanism list and elimination checks are the author's judgement and marked unverified; they describe how to design a picture, not what the model will render. None of the four walkthroughs in `examples/creative.md` has confirmed output.
- **The direction layer borrows from film and design practice.** Framing, camera and colour advice is general craft, not measured behaviour of this model; the decision cap (2–5 items) is a guard against prompt bloat, not a validated threshold.
- **Three channels only.** Multi-panel comics and game HUD are not written up yet. Posters now have `direction/poster.md` for hierarchy, safe title zone, reading path and type-image relation, but complex infographics, multi-column collateral and exact text placement still lack dedicated procedures and testing; many core and craft entries carry over, yet each lacks its own rules.

## Roadmap

- [ ] Same-seed A/B for the remaining unverified claims (template in `sources.md`; first round in [`examples/ab-test.md`](examples/ab-test.md))
- [ ] Four-scenario creative A/B, upsampler off: library (boost), cosmic poster (spectacle), castle bridge (faithful), tea poster (flat print); 2–3 seeds each, blind-rated for first-glance impact, concept distinctiveness, compositional clarity and brief fit
- [ ] Direction-layer comparison: keep the concept fixed and add one decision at a time
- [ ] Multi-seed comparisons: move only the lighting sentence, and separately test SLG, steps, dimensions and corrective phrasing
- [ ] Multi-panel comic channel (blocked on Layout stability)
- [ ] Extend poster work: complex infographics, multi-column collateral, exact text placement (basics live in `direction/poster.md`)
- [ ] Game screenshot / HUD channel
- [ ] ComfyUI and Python API field mapping (the official API uses `uncond_skip_layers`; UIs name it differently)

## Credits

- [OpenMOSS/MOSS-Image](https://github.com/OpenMOSS/MOSS-Image) — model, user guide, captioning spec, Layout schema and the vendored Layout compiler (Apache-2.0). Attribution and pinned compiler source in [NOTICE.md](NOTICE.md) and [`scripts/UPSTREAM.md`](scripts/UPSTREAM.md).
- The bilingual terminology tables and the principle that a term must be reduced to a visible fact are compiled from general photography, cinematography and illustration teaching.

Release history is in [CHANGELOG.md](CHANGELOG.md).

## Legal notice

This project is not legal advice and is provided as is. The user bears all legal risk for generated content and its use, and the project does not force a content filter (private deployments decide their own). Sexual content involving minors or childlike-looking characters is an absolute red line. Read [DISCLAIMER_EN.md](DISCLAIMER_EN.md) ([中文](DISCLAIMER.md)) before use.

## License

[Apache License 2.0](LICENSE), matching upstream MOSS-Image. Commercial use, modification and redistribution are permitted, provided the copyright notice, the `LICENSE` file and the attribution in [NOTICE.md](NOTICE.md) are retained, and modified files are marked as changed. No warranty is given; the license includes an express patent grant.
