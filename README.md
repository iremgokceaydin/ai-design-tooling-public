# Linden Design System

A warm, considered design system for **Linden Health** — an ambient clinical scribe that turns doctor-patient conversations into verified SOAP notes. Every AI-generated claim is traceable to what the patient actually said.

## Tech stack

| Layer | Technology |
|---|---|
| **Framework** | [Next.js 16](https://nextjs.org) (App Router, Turbopack) |
| **UI** | [React 19](https://react.dev) |
| **Styling** | [Tailwind CSS v4](https://tailwindcss.com) + CSS custom properties (design tokens) |
| **Headless components** | [Radix UI](https://radix-ui.com) — Accordion, Dialog, Select, Tabs, Tooltip, Avatar, Scroll Area |
| **AI — canvas chat** | [Anthropic SDK](https://github.com/anthropic-ai/sdk-python) via Next.js Route Handler (`/api/complete`). The designer canvas sends each prompt to `claude-sonnet-4-6`, which returns a structured JSON spec that the frontend renders as a live component preview. |
| **Language** | TypeScript 5 |
| **Icons** | Lucide React |
| **Utilities** | clsx, tailwind-merge, class-variance-authority |

---

## Apps

### Clinician app `/clinician`

The product doctors use during and after a visit.

| Route | What it does |
|---|---|
| `/clinician/queue` | Today's patient queue with status chips |
| `/clinician/visit` | Live visit — VoiceRecorder with waveform and key-moment highlights |
| `/clinician/soap` | SOAP editor — evidence spans link inline to source audio |
| `/clinician/timeline` | Patient history timeline |
| `/clinician/plan` | Holistic care plan |
| `/clinician/handoff` | EMR handoff preview |

Key interactions: clicking an underlined evidence span opens a recording popover with the source quote and a playable audio clip. The VoiceRecorder shows live amplitude bars, amber highlight bands for key moments, and grows as the session progresses.

### Designer app `/designer`

An internal AI-powered design tooling environment.

| Route | What it does |
|---|---|
| `/designer` | Project dashboard |
| `/designer/canvas` | AI canvas — describe a component, Claude drafts it live |
| `/designer/library` | Component library — 17 components with interactive previews |
| `/designer/tokens` | Token editor — tweak brand color, radius, type scale |

The canvas uses the Anthropic API to generate structured component specs (patient cards, stats grids, lab results, timelines, forms) rendered instantly in the preview pane with Desktop / Tablet / Mobile viewports.

---

## Design system

### Tokens

All design tokens are CSS custom properties defined in `app/globals.css`.

| Group | Key tokens |
|---|---|
| **Color** | `--bone-*`, `--walnut-*`, `--terracotta-*`, `--sage-*`, `--amber-*`, `--rose-*` |
| **Semantic** | `--bg`, `--bg-elevated`, `--fg`, `--fg-strong`, `--fg-muted`, `--border` |
| **Typography** | `--font-serif` (Newsreader), `--font-sans` (Abridge / IBM Plex Sans), `--font-mono` (IBM Plex Mono), `--font-button` (Avantt) |
| **Space / radius** | `--radius-sm`, `--radius-md`, `--radius-lg` |
| **Shadow** | `--shadow-sm`, `--shadow-md`, `--shadow-lg` |
| **Motion** | `--duration-fast`, `--duration-base`, `--ease-out` |

### Primitives — `components/linden/primitives.tsx`

| Component | Description |
|---|---|
| `Button` | Primary, secondary, ghost, danger · sm/md/lg · optional icon |
| `Card` | Standard surface · interactive and elevated variants |
| `Chip` | Status pill · sage, amber, rose, neutral, brand · optional dot |
| `Avatar` | Initials or image · neutral, sage, brand tones |
| `Icon` | SVG icon set via name prop |
| `Eyebrow` | Uppercase label for section headings |
| `Divider` | Horizontal or vertical rule |
| `Kv` | Key-value row for metadata |
| `Waveform` | Audio waveform bars with progress, amber highlight bands, timestamp pills |

### Composite — `components/linden/voice-recorder.tsx`

`VoiceRecorder` — full recording UI: pulsing dot, elapsed clock, waveform with key-moment highlight bands, Pause / Resume / End controls, and an amplitude legend. Accepts configurable `highlights` (start, end, label, timestamp), `initialElapsed`, `maxDuration`, and `onEnd` / `onPause` callbacks.

### Clinical components — `components/clinician/`

`EvidenceSpanWithPopover`, `SoapEditor`, `SoapCardPreview` — evidence spans with inline recording popovers (portal-based, click-outside aware, simulated audio player).

---

## Brand

Warm walnut and terracotta on bone-white paper. Newsreader serif for prose, Abridge for UI, Plex Mono for metadata. Single terracotta accent, used sparingly. Every AI claim earns its citation.


```
ANTHROPIC_API_KEY=sk-ant-...
```
