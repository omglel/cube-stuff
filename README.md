# Three.js Interactive Cube

An interactive 3D cube built with [Three.js](https://threejs.org/). Drag to rotate — no auto-spin. Each face is labeled (TOP, BOTTOM, FRONT, BACK, LEFT, RIGHT) and can redirect to a different URL when front-facing and clicked.

## Features

- **Interactive rotation** — click and drag to rotate the cube freely
- **No auto-spin** — cube stays still until you interact with it
- **Auto-align** — stop dragging for 1 second, and the nearest face snaps smoothly to front-facing
- **Text labels** — each face shows its name (TOP, BOTTOM, FRONT, BACK, LEFT, RIGHT)
- **Clickable cursor** — pointer cursor appears over front-facing faces that have a real URL configured
- **Per-face redirects** — each face opens a different URL when clicked while front-facing
- **Color picker** — tint the cube faces in real time
- **Responsive design** — canvas fills the viewport; control panel adapts to mobile
- **WebGL error handling** — context loss/restoration listeners
- **Modern tooling** — ES modules, importmap, no build step required

## Project Structure

```
threejs-spinning-cube/
├── index.html          # Main HTML entry point (Three.js app)
├── css/
│   └── style.css       # Application styles
├── js/                 # Reserved for additional JS modules
├── assets/             # Reserved for images, textures, models
├── README.md           # This file
└── SETUP.md            # Local testing and deployment instructions
```

## Configuration

Edit the `FACE_URLS` array in `index.html` to set where each face redirects:

```javascript
const FACE_URLS = [
  'https://example.com/right',   // RIGHT face (+X)
  'https://example.com/left',    // LEFT face (-X)
  'https://example.com/top',     // TOP face (+Y)
  'https://example.com/bottom',  // BOTTOM face (-Y)
  'https://example.com/front',   // FRONT face (+Z)
  'https://example.com/back',    // BACK face (-Z)
];
```

Replace `https://example.com/...` with your actual destination URLs. A face only shows the pointer cursor and responds to clicks when its URL is set to something other than `example.com`.

## Browser Support

- Chrome, Edge, Firefox, Safari (desktop and mobile)
- Requires WebGL 1.0 support
- ES module / importmap support (all modern browsers)

## Getting Started

See [SETUP.md](./SETUP.md) for local testing instructions, including how to embed this on Squarespace without a premium subscription.

## Built With

- [Three.js r160](https://threejs.org/) — 3D graphics library

## License

MIT