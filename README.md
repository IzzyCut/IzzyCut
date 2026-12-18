# IzzyCut

A video editor that runs in your browser. Cut, layer, and export video without installing anything.

Built by two people who got tired of paying for editing software to make short-form content.

## Features

- **100 transitions** — crossfades, wipes, zooms, and more
- **250 effects** — color grading, glitch, beat-synced animation, and other categories
- **AI-assisted editing** — bring your own API key from Claude, ChatGPT, or another supported provider
- **Timeline editor** — trim, split, reorder, and layer clips
- **Intro sequence** — branded splash on launch, skippable
- **Multi-format export** — resolution and frame rate control, with format presets for TikTok, YouTube, and Reels

## Status

| Feature | State |
| --- | --- |
| Timeline editing | ✅ Working |
| Transitions & effects | ✅ Working |
| AI editing | ✅ Working |
| Export settings | 🚧 In progress |
| Desktop app | 🚧 Coming soon |

## Getting started

### Requirements

- [Node.js](https://nodejs.org) `[version]`
- A modern browser (Chrome, Firefox, Safari, Edge)

### Installation

```bash
git clone https://github.com/[your-username]/izzycut.git
cd izzycut
npm install
npm run dev
```

Then open `http://localhost:[port]` in your browser.

### API key

AI editing requires your own key. Add it in `[settings location]` or set it as an environment variable:

```bash
export IZZYCUT_API_KEY="your-key-here"
```

Your key stays on your machine. Nothing is sent to our servers.

## Tech stack

- **Frontend:** `[framework]`
- **Video processing:** `[library or FFmpeg]`
- **Backend:** `[if applicable]`

## Roadmap

- [ ] Export format selection
- [ ] Resolution and frame rate presets
- [ ] Desktop app
- [ ] `[your next feature]`

## Contributing

Contributions are welcome. Open an issue first if you're planning something large.

```bash
git checkout -b feature/your-feature
git commit -m "add your feature"
git push origin feature/your-feature
```

## License

`[MIT / Apache 2.0 / proprietary]` — this determines whether people can fork and reuse your code, so decide before you publish.

## Links

- Website: `[url]`
- TikTok: [@izzycut](https://tiktok.com/@izzycut)

---

Built with `[love / caffeine / stubbornness]` by `[name]` and `[name]`.
