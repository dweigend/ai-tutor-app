# 🦆 AI Tutor App

UI v4 is a German-language learning interface for the demo course _KI selbst bauen_. It combines interactive explanations, short exercises and a Socratic tutor. The built-in mock tutor runs locally without an API key.

The app takes its cue from **rubber duck debugging**. Explain a problem out loud to a rubber duck and you may spot the gap in your own thinking just by hearing yourself talk it through. Here, you do most of the talking. This duck can ask a follow-up when you get stuck, so you can work out the next step yourself.

> [!WARNING]
> **This is an experimental prototype. The full tutor system still needs work before it can run reliably end to end.**
>
> Some of the UI is pretty wild. I tried building AI pipelines to develop the individual pieces from start to finish. They can get me to a first draft. Getting to the result I had in mind still takes hands-on work, especially on the exercises and other learning interactions.

## How the learning content fits together

Short lessons introduce an idea, and quick exercises give you a chance to make a prediction or try it yourself. Interactive labs give you room to go deeper, change one thing at a time and see what happens. The magazine is for browsing. Its essays and podcast episodes are picked around the course topics so you can come back to an idea from a different angle, at your own pace.

### What the learning environment should support

- **Understanding.** Ask learners to make a prediction or try the task before showing feedback. Offer a small hint first and give more specific help if they are still stuck.
- **Transfer.** Give learners a problem they have not seen before. Lock tutor help and hints during the probe so learners apply the principle on their own.
- **Creative use of knowledge.** Use exploratory labs and open tasks where learners propose an approach before seeing a generated answer, test variations and explain their choices.

## Next steps

I want a toolkit for putting together interactive tutorials, along the lines of shadcn, with primitives like Bits UI and the tutor’s own visual style. The idea is to assemble a lesson from reusable pieces like prediction prompts, sliders, diagrams and feedback.

There are a few building blocks here already. The tutorial toolkit is still to be built. I’ll start by refining the learning components by hand and use that work to decide what belongs in the kit.

## Run locally

Use Node.js `^22.15.0 || >=24.0.0` and npm.

```sh
npm ci
npm run dev -- --host 127.0.0.1 --port 5173
```

Open `http://127.0.0.1:5173`. The app starts in demo mode by default. The top-edge drawer opens settings for the tutor connection, speech and local learning memory. To use a live backend, set `PUBLIC_TUTOR_API_URL` or deploy a `tutor-config.json` that points to a backend implementing the legacy turn-stream API. The app sends requests with cookie credentials to `/api/v1/tutor/turn`, `/api/v1/tutor/stream`, `/api/v1/exercises/evaluate` and `/api/v1/activity/mirror`.

Current `ai-tutor-core` uses Bearer authentication with a session API, including `POST /api/v1/sessions/{id}/inputs` and `GET /api/v1/sessions/{id}/events`. Connecting directly to it requires updating the app's HTTP adapter to use that API. See the [app architecture guide](docs/ARCHITECTURE.md) and [core API guide](https://github.com/dweigend/ai-tutor-core/blob/main/docs/guides/contracts-and-operations.md).

## Development preview gallery

These screenshots show the built-in demo in the development preview. Desktop (1280×800) and mobile (390×844) captures use 2× pixel density.

| Home · desktop                                                       | Exercises · mobile                                             | Tutor · mobile                                                      |
| -------------------------------------------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------- |
| ![Desktop home and its tile grid](docs/screenshots/home-desktop.png) | ![Mobile exercise list](docs/screenshots/exercises-mobile.png) | ![Mobile tutor with the 3D duck](docs/screenshots/tutor-mobile.png) |

| Screen                    | Desktop                                                   | Mobile                                                  |
| ------------------------- | --------------------------------------------------------- | ------------------------------------------------------- |
| Home                      | [Desktop](docs/screenshots/home-desktop.png)              | [Mobile](docs/screenshots/home-mobile.png)              |
| Attention lab             | [Desktop](docs/screenshots/attention-desktop.png)         | [Mobile](docs/screenshots/attention-mobile.png)         |
| Attention bubbles         | [Desktop](docs/screenshots/attention-bubbles-desktop.png) | [Mobile](docs/screenshots/attention-bubbles-mobile.png) |
| Backpropagation lab       | [Desktop](docs/screenshots/backpropagation-desktop.png)   | [Mobile](docs/screenshots/backpropagation-mobile.png)   |
| Exercise list             | [Desktop](docs/screenshots/exercises-desktop.png)         | [Mobile](docs/screenshots/exercises-mobile.png)         |
| Exercise with slider      | [Desktop](docs/screenshots/exercise-slider-desktop.png)   | [Mobile](docs/screenshots/exercise-slider-mobile.png)   |
| Exercise with keypad      | [Desktop](docs/screenshots/exercise-keypad-desktop.png)   | [Mobile](docs/screenshots/exercise-keypad-mobile.png)   |
| Code exercise             | [Desktop](docs/screenshots/exercise-code-desktop.png)     | [Mobile](docs/screenshots/exercise-code-mobile.png)     |
| Sketch exercise           | [Desktop](docs/screenshots/exercise-sketch-desktop.png)   | [Mobile](docs/screenshots/exercise-sketch-mobile.png)   |
| Tutor                     | [Desktop](docs/screenshots/tutor-desktop.png)             | [Mobile](docs/screenshots/tutor-mobile.png)             |
| Tutor options             | [Desktop](docs/screenshots/tutor-options-desktop.png)     | [Mobile](docs/screenshots/tutor-options-mobile.png)     |
| Tutor wardrobe Easter egg | [Desktop](docs/screenshots/tutor-hipster-desktop.png)     | [Mobile](docs/screenshots/tutor-hipster-mobile.png)     |
| Whiteboard                | [Desktop](docs/screenshots/whiteboard-desktop.png)        | [Mobile](docs/screenshots/whiteboard-mobile.png)        |
| Activity                  | [Desktop](docs/screenshots/activity-desktop.png)          | [Mobile](docs/screenshots/activity-mobile.png)          |
| Magazine                  | [Desktop](docs/screenshots/magazine-desktop.png)          | [Mobile](docs/screenshots/magazine-mobile.png)          |
| Interactive essay         | [Desktop](docs/screenshots/magazine-essay-desktop.png)    | [Mobile](docs/screenshots/magazine-essay-mobile.png)    |

## How the prototype works

- **Practice and transfer.** Exercises ask for a prediction or an answer before feedback. Independent probes run with tutor assistance and hints locked.
- **Interactive explanations.** The Attention and Backpropagation labs pair simulations with predictions and formulas rendered by local KaTeX.
- **Tutor and learning memory.** The fullscreen duck handles dialogue. The corner duck can answer questions about the current screen. Visits and notes are stored in the browser and can be reviewed or cleared in the drawer.
- **Whiteboard, activity and magazine.** Draw and hand off a sketch, review dated evidence of practice, or read an interactive essay. External videos load when played.

The app uses deterministic demo fixtures. It explores how tutoring can support assisted practice and still leave room to test unassisted transfer. The repository records software checks. See the [design contract](DESIGN.md) for interaction rules and [ai-tutor-core](https://github.com/dweigend/ai-tutor-core) and [ai-tutor-bench](https://github.com/dweigend/ai-tutor-bench) for the companion backend and evaluation harness.

## Verify and build

Use Node.js 24.5.0 or later for the full test suite. The learning-memory test uses `navigator.locks`.

```sh
npm run lint
npm run check
npm run check:glyphs
npm run check:modules
node --experimental-strip-types --test 'src/**/*.test.ts'
npm run build
npm run preview -- --host 127.0.0.1 --port 4173
```

The static build is written to `build/`. The preview opens at `http://127.0.0.1:4173`.

## AI-assisted development

Generative AI coding, drafting, and image/3D assistance tools were used during development under human architectural direction:

- **Areas of AI use:** Svelte 5 / TypeScript implementation, unit test scaffolding, Blender Python rig/mesh generation (`duck_v3.glb`), editorial illustration generation (`scripts/art-masters/`), German instructional draft iteration, and multi-model code/design review against `DESIGN.md`.
- **Human verification & automated gates:** Design rules (`DESIGN.md`), pedagogical boundaries, citation accuracy, YouTube video metadata/embed checks, AST module checks (`check:modules`), font glyph checks (`check:glyphs`), and WCAG 2.2 AA contrast matrices (`tokens-contrast.test.ts`) were specified, audited, and verified deterministically. No private student records or personal learner data were used at any stage.

## Citation

When citing this prototype in academic or technical work, please reference the specific release tag or commit SHA:

```bibtex
@software{weigend2026aitutorapp,
  author  = {Weigend, David},
  title   = {AI Tutor App: German-Language Socratic Learning Interface and Design System},
  year    = {2026},
  url     = {https://github.com/dweigend/ai-tutor-app},
  note    = {Pin concrete release tag or commit SHA for reproducibility}
}
```

## Licenses

- **Application source code (`src/`, `scripts/`, configs):** [MIT License](LICENSE)
- **Bundled _„KI selbst bauen“_ course demo texts (`src/lib/content/`):** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (code snippets inside tasks under MIT)
- **Bundled fonts (`Archivo`, `JetBrains Mono`):** [SIL Open Font License 1.1](static/fonts/README.md)
- **Third-party libraries, GSAP Standard License note, media embeds & visual assets:** See [**`NOTICES.md`**](NOTICES.md) for complete per-component attribution and redistribution boundaries.
