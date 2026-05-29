<div align="center">

# 🎨 Vibe Mobile

**Turn screenshots into agent-ready prompts.**

Vibe Mobile is a macOS desktop app + Chrome companion extension that converts mobile screenshots, web pages, and screen recordings — annotated with the component you want to change — into terse Markdown prompts you can paste straight into Claude Code, Cursor, or any coding agent.

[**↓ Download for macOS**](https://github.com/bahasa-ai/vibe-mobile-releases/releases/latest) · [**↓ Chrome Extension**](#-vibe-web-inspector-chrome-extension) · [Source (private)](https://github.com/bahasa-ai/vibe-mobile)

</div>

---

## What it does

You're shipping a React Native / Next.js / React app and want to ask your agent to "make this button bigger" or "fix the spacing on this row." Normally you'd:

1. Take a screenshot
2. Open your editor
3. Try to describe in words which element you mean
4. Hope the agent finds the right file

Vibe Mobile collapses steps 2–4 into one drop-and-type. You take an **annotated screenshot** (the Element Inspector overlay on iOS Simulator for mobile, our Chrome extension for web), drop it into the desktop app, write what you want changed in plain words, hit ✨ Generate. The output is a structured Markdown block:

- **`Target component`** — exact React component name (or DOM selector for web)
- **`Screen file`** — file path inferred from the inspector overlay
- **`Visible context`** — text/icon on the element so the agent can grep
- **`Layout`** — flex direction, padding, dimensions
- **`URL`** + **`DOM path`** — for web captures, the route and full ancestry
- **`User comment`** — your message, verbatim, untouched
- A short factual screen description for orientation

Drop into any coding agent and it has everything it needs to find the file and make the change.

---

## 📱 Vibe Mobile (macOS Desktop App)

The main app. Universal binary for Apple Silicon Macs. Notarized + stapled — opens without Gatekeeper warnings.

### Install

1. **Download** [`Vibe-Mobile_<version>_aarch64.dmg`](https://github.com/bahasa-ai/vibe-mobile-releases/releases/latest)
2. **Open** the .dmg and drag **Vibe Mobile** into `/Applications`
3. **Launch** and paste your [Gemini API key](https://aistudio.google.com/app/apikey) on first run (stored in your macOS Keychain, never sent anywhere else)

Auto-updates: the app polls this repo on launch and surfaces an in-app banner when a new version is available. One-click apply.

### What's in the desktop app

- **Drag & drop / paste** screenshots or screen recordings (.mp4 / .mov / .webm)
- **Group multiple captures** into one item when one comment describes a multi-screen change
- **Choose your model** — Gemini 3 Flash (fast) or Gemini 3 Pro (more nuanced)
- **History** — every generated prompt saved locally for re-use
- **Save / Open sessions** to JSON so a whole investigation can be archived or shared
- **Auto-retry on Gemini blips** — 5 attempts with backoff, so transient failures don't waste your time

### Mobile workflow

In iOS Simulator: `⌘ D` → **Toggle Inspector** → tap the element you want → `⌘⇧4` → drop into Vibe Mobile.

The RN Element Inspector draws a breadcrumb, file hint, and layout strip on the screenshot itself. Gemini reads it directly from the pixels.

---

## 🧪 Vibe Web Inspector (Chrome Extension)

For web apps that don't have RN's built-in inspector. Draws a Vibe-Mobile-friendly annotation overlay on any React (or non-React) web page so screenshots feed the same desktop flow.

### Install

1. **Download** [`vibe-web-inspector-v<version>.zip`](https://github.com/bahasa-ai/vibe-mobile-releases/releases/latest)
2. **Unzip** anywhere (e.g. `~/vibe-web-inspector/`)
3. Open `chrome://extensions` (works in Chrome, Edge, Brave, Dia, Arc — anything Chromium)
4. Toggle **Developer mode** on (top right)
5. Click **Load unpacked** → pick the unzipped folder
6. Pin the 🎨 icon to your toolbar

### Web workflow

1. **`⌥⇧V`** (or click the icon) → enter inspect mode
2. **Hover** any element → live breadcrumb + bounding box + URL + layout metrics
3. **`F`** to freeze the annotation (important for tooltips / popovers / dropdowns that disappear on hover)
4. **`↑` / `↓`** to walk parent / child components in the React fiber tree (or DOM tree if production-minified)
5. **`S`** to capture an annotated PNG to your `~/Downloads` folder
6. Drop the PNG into Vibe Mobile desktop

The annotation panel sits on one edge of the viewport with the label **"🎨 ANNOTATION · Vibe Web Inspector"** so the receiving agent can tell at a glance that this dark band is metadata layered on top of the app, not part of the app's own UI.

### What the inspector extracts

- **URL** of the page (route context)
- **Full DOM breadcrumb** — `html > body > main > section.hero > h1.title` style chain
- **Component name** from React fiber when available; CSS selector fallback (`[data-testid="…"]`, `tag.class`, `tag#id`) when not
- **Visible text** (and "nearby" text from a DOM ancestor when the element itself is an empty wrapper like a brand container)
- **Layout metrics** — same `flexDirection · padding · WxH` format as RN's inspector so the desktop pipeline reads both formats identically

Works best with React apps in dev mode (component names are readable). Production-minified bundles fall back to CSS selectors which the agent can still grep against the source.

---

## How it looks

### 1. Vibe Web Inspector on a live web app

The annotation panel locks onto the chosen element (here the page's `h1` headline), labels itself clearly as metadata, and shows everything the agent needs — URL, full DOM path, layout, visible text.

![Vibe Web Inspector annotating a hero headline on meeting.ai](docs/01-web-inspector-in-action.png)

### 2. Vibe Mobile desktop — the captured PNG dropped in with a one-line note

Drop the PNG, write what you want changed in plain words ("make typing animation on this element"), hit **✨ Generate Prompt** (`⌘ Enter`).

![Vibe Mobile desktop with the captured PNG and a one-line note](docs/02-vibe-mobile-desktop.png)

### 3. Generated prompt (paste into Claude Code / Cursor)

```markdown
# Mobile UI feedback (1 item)

_Generated 2026-05-29T04:26:08Z by Vibe Mobile._

---

## Item 1

> **User comment**: "make typing animation on this element"

**URL**: `meeting.ai/en`
**DOM path**: `html > body.plus_jakarta_sans > main.flex > section.fl-px-3/10 > div.relative > div.flex > div.lg:flex-1 > h1#hero-title`
**Target component**: `h1#hero-title`
**Visible context**: "Turn Meetings into Mind Map Summaries Securely"
**Layout**: block · padding 0 · 940 × 180

_Source: `vibe-capture-2026-05-29_04-26-08.png` — The meeting.ai landing page hero with the main headline highlighted by the Vibe Web Inspector. The annotation panel below identifies the element as the page's `h1#hero-title` element on the `meeting.ai/en` route._
```

The receiving agent has the route file (`meeting.ai/en` → `app/(landing)/page.tsx` or wherever), the element id (`hero-title`), the visible text to grep, and the user's intent. Finding and animating the headline becomes a one-step task.

---

## Workflow summary

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐     ┌──────────────┐
│  iOS Simulator  │     │ Vibe Web Insp.  │     │  Vibe Mobile    │     │ Coding Agent │
│  (⌘D Inspector) │     │ (Chrome ext)    │     │  (Desktop)      │     │ (Claude/etc) │
│                 │     │                 │     │                 │     │              │
│  ⌘⇧4 ─────────────────────────────────→ │  Drop PNG      │     │              │
│                 │ or  │  S → capture ──────→ │  + Comment ─────────→ │  ⌘V Paste    │
│                 │     │                 │     │  + Gen.        │     │  → Make      │
│                 │     │                 │     │  ⌘ Enter        │     │    change    │
└─────────────────┘     └─────────────────┘     └─────────────────┘     └──────────────┘
```

---

## Auto-update (desktop only)

The desktop app polls this repo's `latest.json` on launch. When a new version ships, an in-app banner appears with a one-click "Update now". No manual download needed after the initial install.

The Chrome extension doesn't auto-update yet — re-download the zip from the latest release and load-unpacked again when you want the new version. Chrome Web Store listing is on the roadmap.

---

## Privacy

Vibe Mobile is a local-first tool. The only network traffic is:

- Your screenshots + your comment → **Google Gemini API** (using your own API key) for structural extraction
- Update checks → this **GitHub releases repo** on launch

No analytics, no telemetry, no third parties. Your API key lives in your macOS Keychain. The Chrome extension never makes any network call — it only reads the DOM you tell it to inspect.

---

## Source

Source code lives at <https://github.com/bahasa-ai/vibe-mobile> (Bahasa AI org members only). Issues and feedback welcome.

---

## License

© Bahasa AI. All rights reserved.
