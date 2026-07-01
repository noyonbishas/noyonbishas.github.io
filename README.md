# Signal Across Distance — A Memory in Five Fragments

A futuristic, single-page storytelling site retelling the memoir as a
"recovered memory archive."

## Structure
```
signal-archive/
├── index.html      → page structure & content
├── css/
│   └── style.css    → all styling (dark neon / sci-fi theme)
├── js/
│   └── script.js     → particle field, scroll reveals, sync progress bar
└── README.md
```

## Run it
Just open `index.html` in any modern browser — no build step, no
dependencies beyond the Google Fonts link already in the HTML `<head>`.

For local development with live reload, you can also serve it:
```
npx serve .
```

## Features
- Animated particle/starfield background (HTML5 canvas)
- Scroll-triggered reveal animations per chapter ("fragment")
- Live "SYNC %" progress bar tied to scroll position
- Pulsing timeline nodes down a vertical rail
- Gradient-animated headline
- Fully responsive, respects `prefers-reduced-motion`
