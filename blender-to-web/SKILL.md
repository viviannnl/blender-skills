---
name: "blender-to-web"
description: "Use when the user wants to put a Blender model or scene on a web page with Three.js: prepping the .blend, exporting glTF/.glb, and generating a working viewer page."
---

# Blender → Three.js web page

Based on Soft8Soft's "Making 3D web apps with Blender and Three.js" tutorial and its MIT-licensed starter project (github.com/Soft8Soft/threejs-blender-template), updated for current Three.js APIs.

The pipeline: **build in Blender → export glTF 2.0 → load it in a small Three.js page → serve the folder over a local web server.**

## 1. Check the Blender scene first

glTF and Three.js support only part of what Blender can do. Before exporting, check the scene against these limits and tell the user which ones it breaks:

| Item | What works on the web |
|---|---|
| Polygon count | Low to mid poly, roughly 100k–500k triangles for the whole scene |
| Materials | One **Principled BSDF** node per material. Other node setups get lost on export |
| Textures | Base Color, Metallic, Roughness, AO, Normal Map, Emission only |
| UV maps | At most 2. Metallic and Roughness must share one UV map |
| Texture transforms | At most one Mapping node (offset/rotation/scale) |
| Lights & World nodes | Not carried over. Lighting is set up in JS, ideally with one HDR environment map |
| Camera | Set up in JS, not taken from Blender |
| Animation | Object location/rotation/scale, shape keys, and bones only. Played back in JS |

Tip: when the user wants it to look "as nice as in Blender", suggest **baking** lighting and shadows into textures (Cycles → Bake), because Three.js won't match the Blender viewport exactly.

## 2. Export settings

1. Object → Apply → All Transforms (fixes wrong scale and rotation).
2. File → Export → glTF 2.0 (.glb/.gltf). If it's missing, enable the "Import-Export: glTF 2.0 format" add-on in Preferences → Add-ons.
3. Format: **glTF Binary (.glb)**, which puts the model, textures, and animation into one file.
4. Turn on: +Y Up, Apply Modifiers. Animation too, if there is any.
5. If the file is large, turn on Draco mesh compression. Draco only shrinks geometry, so for large textures resize them to 1K–2K or convert them to WebP/JPEG instead. If Draco is on, the viewer must also set up DRACOLoader (see the variations below).

## 3. Project folder

```
my-3d-site/
  index.html
  model.glb          # exported from Blender
  environment.hdr    # equirectangular HDRI, e.g. from polyhaven.com (1K–2K is enough)
  server.py          # optional, for running the server from inside Blender
```

## 4. index.html (modern version of the starter template)

The original template copies `three.module.js` and the loaders into the folder and uses `renderer.outputEncoding = THREE.sRGBEncoding`. That API was removed in newer Three.js releases. Use this version instead. It pins a Three.js version from a CDN through an import map:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Blender → Three.js</title>
  <style>html,body{margin:0;height:100%;overflow:hidden;background:#111}</style>
  <script type="importmap">
  { "imports": {
      "three": "https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js",
      "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/"
  } }
  </script>
</head>
<body>
<script type="module">
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { RGBELoader } from 'three/addons/loaders/RGBELoader.js';

const MODEL = 'model.glb';
const HDR = 'environment.hdr';
const SHOW_HDR_BACKGROUND = false; // true = HDR as background, false = solid color

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.setSize(innerWidth, innerHeight);
renderer.toneMapping = THREE.ACESFilmicToneMapping;   // closest to Blender's Filmic/AgX look
renderer.toneMappingExposure = 1;
renderer.outputColorSpace = THREE.SRGBColorSpace;      // replaces old outputEncoding
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x111111);

const camera = new THREE.PerspectiveCamera(45, innerWidth / innerHeight, 0.1, 100);
camera.position.set(-1.8, 0.6, 2.7);

const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;

const clock = new THREE.Clock();
let mixer = null;

// HDR = image-based lighting, the recommended way to light glTF on the web
new RGBELoader().load(HDR, (tex) => {
  tex.mapping = THREE.EquirectangularReflectionMapping;
  scene.environment = tex;
  if (SHOW_HDR_BACKGROUND) scene.background = tex;
});

new GLTFLoader().load(MODEL, (gltf) => {
  const model = gltf.scene;
  scene.add(model);

  // Auto-frame: center the model and fit the camera to it
  const box = new THREE.Box3().setFromObject(model);
  const size = box.getSize(new THREE.Vector3()).length();
  const center = box.getCenter(new THREE.Vector3());
  controls.target.copy(center);
  camera.position.copy(center).add(new THREE.Vector3(-0.6, 0.3, 1).normalize().multiplyScalar(size * 1.2));
  camera.near = size / 100; camera.far = size * 100; camera.updateProjectionMatrix();
  controls.minDistance = size * 0.3; controls.maxDistance = size * 5;

  // Play Blender animations, if any
  if (gltf.animations.length) {
    mixer = new THREE.AnimationMixer(model);
    gltf.animations.forEach((clip) => mixer.clipAction(clip).play());
  }
}, undefined, (err) => console.error('Model failed to load:', err));

addEventListener('resize', () => {
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
});

renderer.setAnimationLoop(() => {
  const dt = clock.getDelta();
  if (mixer) mixer.update(dt);
  controls.update();
  renderer.render(scene, camera);
});
</script>
</body>
</html>
```

Notes on what changed from the original template:
- The original renders only when the camera moves (no animation loop). That's fine for a still model, but it can't play animations or damping, so this version uses `setAnimationLoop`.
- The model is auto-framed, so any model size works without hand-tuning the camera.
- If the user wants no CDN (offline use), copy `three.module.js` and the addon files into the folder and point the import map at local paths.

## 5. Running it locally

Opening index.html by double-clicking shows a **blank page**, because browsers block loading .glb/.hdr from `file://`. A local server is required. Use any one of these:

- Terminal, in the project folder: `python3 -m http.server 8000`, then open http://localhost:8000
- VS Code: the "Live Server" extension
- From inside Blender (no separate Python needed): open this script in Blender's Text Editor, save it into the project folder, and press ▶ Run:

```python
# server.py: serves the folder this script is saved in at http://localhost:8000
import bpy, os, threading, functools
from http.server import HTTPServer, SimpleHTTPRequestHandler

root = os.path.dirname(bpy.path.abspath(bpy.context.space_data.text.filepath))
handler = functools.partial(SimpleHTTPRequestHandler, directory=root)
httpd = HTTPServer(('localhost', 8000), handler)
threading.Thread(target=httpd.serve_forever, daemon=True).start()
print('Serving', root, 'at http://localhost:8000')
```
The script must be saved to disk first (an unsaved text block has no path). The server stops when Blender closes. If port 8000 is busy, change it.

## 6. Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| Blank page | Opened via file://, so use a local server. Or check the browser console (F12) for 404s on the file names |
| Model is black or very dark | No lighting: the HDR failed to load or is missing. Check the path, or add `new THREE.AmbientLight(0xffffff, 1)` |
| Colors washed out or too dark | Make sure `outputColorSpace = SRGBColorSpace` is set and the tone mapping is ACES |
| Material looks different from Blender | A non-Principled node setup was used. Simplify it, or bake it to textures |
| Wrong size or rotation | Apply All Transforms before export, and keep +Y Up on |
| Huge file or slow load | Shrink textures, decimate the mesh, use Draco for geometry |
| "No DRACOLoader instance provided" | Draco was on at export. Add DRACOLoader: `import { DRACOLoader } from 'three/addons/loaders/DRACOLoader.js'; const d = new DRACOLoader(); d.setDecoderPath('https://www.gstatic.com/draco/versioned/decoders/1.5.7/'); loader.setDRACOLoader(d);` |
| Animation doesn't play | Check that animation was included at export and that `gltf.animations` isn't empty |

## 7. Easier alternatives to mention when they fit

- **`<model-viewer>`** (Google): a single HTML tag for a rotatable product viewer. No JS needed.
- **Verge3D** (Soft8Soft, the tutorial's own product): a paid Blender add-on that matches the Blender look more closely and adds no-code interactivity ("Puzzles"). It has a watermarked trial.

## How to work with the user

1. Ask for (or find) their .glb. If they only have a .blend, walk them through steps 1–2 above.
2. Generate index.html with their file name. Add an HDR if they have one, otherwise use an ambient plus directional light fallback.
3. Tell them how to run it (step 5) in one or two lines, matched to their setup.
4. For extras (scroll animations, click interactions, hotspots), build on the same page and point them to threejs.org/examples.