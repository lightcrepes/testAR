# CLAUDE.md — AI Assistant Guide for testAR

## Project Overview

**testAR** is a minimal, static web-based 3D/AR viewer built with [A-Frame](https://aframe.io/). It loads and renders a glTF 3D model in the browser with vertex color support. There is no build system, no package manager, and no test framework — the project is a single self-contained HTML file with one local 3D asset.

---

## Repository Structure

```
testAR/
├── index.html     # Entire application — A-Frame scene + custom component
├── hello.glb      # Local glTF 2.0 binary 3D model (backup/alternate asset)
└── README.md      # Minimal title-only readme
```

---

## Technology Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Scripting | Vanilla JavaScript (no bundler) |
| 3D Framework | [A-Frame 1.4.0](https://aframe.io/releases/1.4.0/) (CDN) |
| Underlying renderer | Three.js (accessed via A-Frame's API) |
| 3D Asset format | glTF 2.0 binary (`.glb`) |

---

## How It Works

### Scene composition (`index.html`)

A-Frame uses a declarative, HTML-tag-based API. The scene contains two entities:

```html
<a-scene>
  <a-entity
    gltf-model="<url>"        <!-- loads the glTF model -->
    material="vertexColors:vertex"
    model-loaded              <!-- attaches the custom component below -->
    position="0 -2 -3"
    rotation="0 0 0"
    scale="2 2 2">
  </a-entity>
  <a-camera position="0 0 0"></a-camera>
</a-scene>
```

### Custom A-Frame component (`model-loaded`)

Registered inline via `AFRAME.registerComponent()`. It listens for the `model-loaded` event and then traverses the Three.js mesh hierarchy to force vertex colors on every sub-mesh material:

```javascript
AFRAME.registerComponent('model-loaded', {
  init: function () {
    this.el.addEventListener('model-loaded', () => {
      const obj = this.el.getObject3D('mesh');
      obj.traverse(node => {
        if (node.isMesh) {
          node.material.vertexColors = true;
        }
      });
    });
  }
});
```

**Why this is needed**: A-Frame's declarative `material="vertexColors:vertex"` attribute does not always propagate into sub-meshes of a hierarchical glTF model, so the component manually sets `THREE.Material.vertexColors = true` after load.

### External model

The currently active model is loaded from an external Aliyun OSS URL:

```
https://dctmzhanzhan.oss-cn-shanghai.aliyuncs.com/helllo-2.glb
```

`hello.glb` in the repo root is a local asset (613 KB) that can be used as a drop-in replacement by changing the `gltf-model` attribute to `./hello.glb` — useful for offline development or if the CDN becomes unavailable.

---

## Development Workflow

### Running locally

Because this is a plain HTML file, you can open it directly. However, browsers block local resource loads from `file://` origins. Use any static file server:

```bash
# Python 3
python3 -m http.server 8080

# Node.js (npx)
npx serve .

# Then open http://localhost:8080
```

### Switching to the local model

Edit `index.html` line 10 — change the `gltf-model` attribute:

```html
<!-- from -->
gltf-model="https://dctmzhanzhan.oss-cn-shanghai.aliyuncs.com/helllo-2.glb"

<!-- to -->
gltf-model="./hello.glb"
```

### Upgrading A-Frame

The CDN script tag in `<head>` pins the version:

```html
<script src="https://aframe.io/releases/1.4.0/aframe.min.js"></script>
```

To upgrade, replace `1.4.0` with the desired version. Check the [A-Frame changelog](https://github.com/aframevr/aframe/blob/master/CHANGELOG.md) for breaking changes, particularly around `vertexColors` and material handling.

---

## Key Conventions

- **No build step** — edit HTML directly; changes are immediately reflected on page reload.
- **No package.json** — do not introduce npm dependencies without explicit discussion. If a build system becomes necessary, document the decision clearly.
- **No linter/formatter** — maintain consistent 2-space indentation as used in the existing file.
- **Single-file principle** — keep JavaScript inline in `index.html` unless the script grows substantially; only then consider splitting into a separate `.js` file.
- **A-Frame component pattern** — additional behaviors should be added as named `AFRAME.registerComponent()` calls, not as ad-hoc event listeners directly on DOM elements.
- **Three.js access** — always access Three.js objects through A-Frame's API (`el.getObject3D()`, `el.object3D`, etc.) rather than importing Three.js directly.

---

## Branching and Git

- **Main branch**: `master`
- **Feature/AI branches**: `claude/<session-id>` convention is in use
- Commit messages have historically been brief (`Update index.html`); prefer descriptive messages for future commits.
- No CI/CD pipeline exists. There is no automated test or lint gate.

---

## Common Tasks for AI Assistants

| Task | Where to act |
|---|---|
| Change model position/scale/rotation | `index.html` — entity attributes `position`, `scale`, `rotation` |
| Swap the 3D model | `index.html` — `gltf-model` attribute (line 10) |
| Add lighting | `index.html` — add `<a-light>` tags inside `<a-scene>` |
| Add more A-Frame components | `index.html` — `AFRAME.registerComponent()` in the `<script>` block |
| Enable AR mode (WebXR) | `index.html` — add `vr-mode-ui` and `webxr` attributes to `<a-scene>` |
| Replace local model | Replace `hello.glb` with a new `.glb` file and update the `gltf-model` attribute |

---

## External Dependencies (CDN only)

| Library | Version | URL |
|---|---|---|
| A-Frame | 1.4.0 | `https://aframe.io/releases/1.4.0/aframe.min.js` |

No other external dependencies. The external glTF model URL (`dctmzhanzhan.oss-cn-shanghai.aliyuncs.com`) is a content asset, not a code dependency.
