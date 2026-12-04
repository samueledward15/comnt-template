# Comnt lesson template · قالب درس Comnt

Starter for every Comnt Academy subject app: plain HTML lessons, step-by-step navigation,
lesson components, kits per subject, offline PWA. No build step — deploy the folder as-is on Vercel.

- **Start here:** [HOW-TO-ADD-A-LESSON.md](HOW-TO-ADD-A-LESSON.md) (Arabic, 5 steps)
- **All components with copy-paste markup:** `components.html`
- **Demo lesson:** «إزاي تذاكر مع Comnt» in `index.html`

## Files
| Path | What |
|---|---|
| `index.html` | The course: `.cl-folder` → `.cl-unit` → `section[data-step]` |
| `components.html` | Component reference + kit switcher |
| `comnt/comnt-lesson.css` | Boards, pen colours, components, kits (`core`, `physics`, `bio`, `engineering`) |
| `comnt/comnt-lesson.js` | Reads the course tree → Comnt Nav config; makes components interactive |
| `comnt/comnt-nav.*` | Comnt Nav v1 (source of truth: `comnt-academy/ui/v1`) |
| `comnt/mint/*.svg` | Dr. Mint poses: wave, explain, think, wow, gotit, tea |
| `sw.js`, `manifest.webmanifest`, `icons/` | Installable, works offline |

## Conventions
Explanations in Egyptian colloquial, questions in MSA, numbers/symbols/units in English.
Pen colours: yellow = formulas/answers, coral = warnings, green = checked, orange = exam traps.
Flat shapes, 3px outlines, no gradients, no shadows.
