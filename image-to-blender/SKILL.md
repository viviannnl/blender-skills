---
name: "image-to-blender"
description: "Use when the user gives a reference image (photo, render, concept art, product shot) and wants it recreated as a Blender scene or model, via a bpy script, a render-and-compare loop, or AI image-to-3D for organic objects."
---

# Image → Blender

Turn a reference image into a Blender scene that matches it: the same objects, camera, lighting, colors and mood. The work is a loop, not a one-shot script:

**analyze the reference → plan → write one parametric script → render → compare against the reference → fix → repeat → deliver.**

Talk to the user in their language. Keep the code comments in the user's language too, since they will tweak the parameters.

## 0. Pick the route

| What's in the image | Route |
|---|---|
| Scenes, rooms, arrangements, products, hard-surface, architecture, stylized or low-poly, anything made of repeated parts (a tree with lights, a shelf, a city block) | **A. Procedural bpy reconstruction** (default) |
| A single organic hero object: a character, creature, sculpture, plush toy, food item, or face | **B. AI image-to-3D**, then clean up in Blender |
| An organic hero object inside a scene | **Hybrid**: B for the hero, A for everything else |
| Architecture or interiors where the exact perspective matters | A, plus camera matching (§4) |

Say which route you picked and why in one line, then go. Never pretend a procedural script will reproduce a realistic human face or a specific character. That's what route B is for. Also don't reproduce copyrighted characters or logos. Recreate the *kind* of thing instead.

## 1. Check the environment

Find Blender, and test it before relying on it:
```bash
command -v blender \
  || ls /Applications/Blender.app/Contents/MacOS/Blender 2>/dev/null \
  || ls "/c/Program Files/Blender Foundation"/*/blender.exe 2>/dev/null
blender -b --version | head -1      # remember the version: the API differs between 4.x and 5.x
```
- **Blender is available** (e.g. in Claude Code on the user's machine): run the full loop yourself, headless.
- **BlenderMCP tools are connected** (`execute_blender_code`, `get_viewport_screenshot`…): run the same scripts through them, and use viewport screenshots for quick checks.
- **No Blender** (e.g. a cloud sandbox): write the scripts, syntax-check them with `python3 -m py_compile`, and tell the user plainly that they haven't been run. Ask them to send back a render (and any error text) so you can do the compare loop with their image.

Project layout:
```
<project>/
  ref/reference.jpg
  lib/blender_helpers.py     # §3, copied verbatim
  tools/image_check.py       # §5, copied verbatim
  build_scene.py             # the parametric scene script
  renders/iter_01.png …      # every iteration is kept
  renders/compare_01.png …   # side-by-side with the reference
  scene.blend
  NOTES.md                   # analysis + decisions + remaining differences
```

## 2. Analyze the reference (write it into NOTES.md before writing any scene code)

Look at the image carefully, and **measure what can be measured**:
```bash
blender -b --python tools/image_check.py -- analyze ref/reference.jpg
```
That gives the aspect ratio (use it for the render resolution), the luminance distribution (how dark or high-key the image is, and whether highlights clip), the brightness per region (where the light comes from), and a 6-color palette with each color's share. **Use the measured hex colors.** Don't guess colors by eye, and convert them with `hex_color()`, which turns sRGB into linear.

Then fill in this checklist:

1. **Inventory.** Every visible object, its approximate **real-world size in meters**, its count (e.g. "~90 ornaments, 4–7 cm"), and its position relative to the others. Note what is cropped by the frame.
2. **Camera.**
   - Height: eye level is about 1.6 m, a low angle is about 0.3 m, a top-down view is overhead.
   - Pitch: where is the horizon? Is the camera looking up or down?
   - Focal length: wide means strong perspective and converging verticals (16–28 mm). Normal is 35–50 mm. Tele means flattened depth (85 mm+). Phone photos are usually about 26 mm equivalent.
   - Depth of field: what is blurred?
3. **Lighting.**
   - Key light direction and hardness (are the shadow edges sharp or soft?).
   - Color temperature: candle 1900 K, tungsten bulb 2700 K, warm white 3000 K, noon sun 5500 K, overcast sky 6500 K, shade 8000 K+.
   - Practical lights visible in the frame (lamps, screens, fairy lights).
   - Fill or bounce light, and the overall contrast.
   - Time of day, indoor or outdoor.
4. **Materials.** For each object, give PBR estimates: base color (measured), roughness (mirror 0.05, satin 0.3–0.5, matte 0.8+), metallic (0 or 1, almost never in between), plus transmission, subsurface or emission where relevant.
5. **Atmosphere and post.** Fog or haze, bloom on bright sources, vignette, grain, how saturated the image looks.
6. **Style.** Photoreal, stylized, toon, or low-poly. This decides the engine (§6) and the level of detail.
7. **Priorities.** The 3–5 things that make this image *this image* (e.g. "warm glow from inside the tree, low camera looking up, dark room"). Match these first. Everything else is secondary.

## 3. Build: one parametric script

Copy this helper library verbatim to `lib/blender_helpers.py`. It hides the 4.x/5.x API differences (§7):

```python
# blender_helpers.py: version-safe building blocks (Blender 4.0 to 5.x)
import bpy, bmesh, math, random
from mathutils import Vector, Matrix

V = bpy.app.version

# ---------- color ----------
def srgb_to_linear(c):
    return tuple(x / 12.92 if x <= 0.04045 else ((x + 0.055) / 1.055) ** 2.4 for x in c)

def hex_color(h):
    """'#c8102e' (sRGB, as measured from the reference) -> linear RGB for Blender"""
    h = h.lstrip('#')
    return srgb_to_linear([int(h[i:i + 2], 16) / 255 for i in (0, 2, 4)])

def kelvin(k):
    """Color temperature -> linear RGB (Tanner Helland approximation)"""
    t = k / 100
    r = 1.0 if t <= 66 else 1.292936186 * (t - 60) ** -0.1332047592
    g = 0.390081579 * math.log(t) - 0.631841443 if t <= 66 else 1.129890861 * (t - 60) ** -0.0755148492
    b = 1.0 if t >= 66 else (0.0 if t <= 19 else 0.543206789 * math.log(t - 10) - 1.196254089)
    return srgb_to_linear([min(1, max(0, x)) for x in (r, g, b)])

# ---------- scene ----------
def clear_scene():
    for o in list(bpy.data.objects):
        bpy.data.objects.remove(o, do_unlink=True)
    for coll in (bpy.data.meshes, bpy.data.materials, bpy.data.lights,
                 bpy.data.cameras, bpy.data.images, bpy.data.curves):
        for b in list(coll):
            if b.users == 0:
                coll.remove(b)

def collection(name, parent=None):
    c = bpy.data.collections.get(name) or bpy.data.collections.new(name)
    parent = parent or bpy.context.scene.collection
    if c.name not in parent.children:
        parent.children.link(c)
    return c

def link(obj, coll=None):
    (coll or bpy.context.scene.collection).objects.link(obj)
    return obj

# ---------- materials ----------
_ALIASES = {  # 4.0 renamed many Principled inputs; accept both
    "Emission Color": ["Emission Color", "Emission"],
    "Subsurface Weight": ["Subsurface Weight", "Subsurface"],
    "Specular IOR Level": ["Specular IOR Level", "Specular"],
    "Coat Weight": ["Coat Weight", "Clearcoat"],
    "Coat Roughness": ["Coat Roughness", "Clearcoat Roughness"],
    "Transmission Weight": ["Transmission Weight", "Transmission"],
    "Sheen Weight": ["Sheen Weight", "Sheen"],
}

def _tree(mat):
    try:
        mat.use_nodes = True  # deprecated no-op in 5.x, required in 4.x
    except Exception:
        pass
    nt = mat.node_tree
    out = next((n for n in nt.nodes if n.type == 'OUTPUT_MATERIAL'), None) \
        or nt.nodes.new('ShaderNodeOutputMaterial')
    return nt, out

def set_input(node, name, value):
    for n in _ALIASES.get(name, [name]):
        if n in node.inputs:
            node.inputs[n].default_value = value
            return True
    print(f"[warn] input '{name}' not found on {node.name}")
    return False

def pbr(name, color, roughness=0.5, metallic=0.0, inputs=None):
    """color: linear RGB tuple (use hex_color() for measured colors)"""
    mat = bpy.data.materials.new(name)
    nt, out = _tree(mat)
    bsdf = next((n for n in nt.nodes if n.type == 'BSDF_PRINCIPLED'), None)
    if bsdf is None:
        bsdf = nt.nodes.new('ShaderNodeBsdfPrincipled')
        nt.links.new(bsdf.outputs[0], out.inputs['Surface'])
    set_input(bsdf, "Base Color", (*color, 1))
    set_input(bsdf, "Roughness", roughness)
    set_input(bsdf, "Metallic", metallic)
    for k, v in (inputs or {}).items():
        set_input(bsdf, k, v)
    mat.diffuse_color = (*color, 1)  # solid-view color
    return mat

def emissive(name, color, strength):
    mat = bpy.data.materials.new(name)
    nt, out = _tree(mat)
    for n in [n for n in nt.nodes if n != out]:
        nt.nodes.remove(n)
    em = nt.nodes.new('ShaderNodeEmission')
    em.inputs['Color'].default_value = (*color, 1)
    em.inputs['Strength'].default_value = strength
    nt.links.new(em.outputs[0], out.inputs['Surface'])
    mat.diffuse_color = (*color, 1)
    return mat

def assign(obj, mat):
    obj.data.materials.clear()
    obj.data.materials.append(mat)

# ---------- geometry ----------
def mesh_from_bmesh(bm, name, mat=None, coll=None, smooth=False):
    me = bpy.data.meshes.new(name)
    bm.to_mesh(me)
    bm.free()
    if smooth:
        for p in me.polygons:
            p.use_smooth = True
    if mat:
        me.materials.append(mat)
    return link(bpy.data.objects.new(name, me), coll)

def bevel(obj, width=0.004, segments=2):
    """Nothing real has a perfectly sharp edge; this is the cheapest realism win."""
    m = obj.modifiers.new("Bevel", 'BEVEL')
    m.width, m.segments, m.limit_method = width, segments, 'ANGLE'
    return m

def orient(location, direction):
    """Matrix placing local +Z along `direction` at `location`"""
    return Matrix.Translation(location) @ Vector(direction).to_track_quat('Z', 'Y').to_matrix().to_4x4()

# ---------- camera ----------
def fov_to_lens(hfov_deg, sensor=36.0):
    return sensor / (2 * math.tan(math.radians(hfov_deg) / 2))

def camera(location, target, lens=35.0, sensor=36.0, dof_target=None, fstop=2.8):
    cd = bpy.data.cameras.new("Camera")
    cd.lens, cd.sensor_width = lens, sensor
    cam = link(bpy.data.objects.new("Camera", cd))
    cam.location = Vector(location)
    cam.rotation_euler = (Vector(target) - cam.location).to_track_quat('-Z', 'Y').to_euler()
    if dof_target is not None:
        cd.dof.use_dof = True
        cd.dof.focus_distance = (Vector(dof_target) - cam.location).length
        cd.dof.aperture_fstop = fstop
    bpy.context.scene.camera = cam
    return cam

def reference_overlay(cam, image_path, alpha=0.5):
    """Show the reference through the camera view, so the user can nudge the framing"""
    img = bpy.data.images.load(image_path, check_existing=True)
    cam.data.show_background_images = True
    bg = cam.data.background_images.new()
    bg.image, bg.alpha = img, alpha

# ---------- lights / world ----------
def light(kind, location, energy, temp_k=5500, size=0.5, target=None, coll=None):
    """kind: 'POINT' | 'SUN' | 'SPOT' | 'AREA'. energy: W (sun: W/m2, ~3-10 daylight)"""
    ld = bpy.data.lights.new(f"{kind.title()}Light", kind)
    ld.energy, ld.color = energy, kelvin(temp_k)
    if kind == 'AREA':
        ld.size = size
    elif kind in ('POINT', 'SPOT'):
        ld.shadow_soft_size = size
    elif kind == 'SUN':
        ld.angle = math.radians(size)
    lo = link(bpy.data.objects.new(ld.name, ld), coll)
    lo.location = Vector(location)
    if target is not None:
        lo.rotation_euler = (Vector(target) - lo.location).to_track_quat('-Z', 'Y').to_euler()
    return lo

def _world():
    w = bpy.context.scene.world or bpy.data.worlds.new("World")
    bpy.context.scene.world = w
    try:
        w.use_nodes = True
    except Exception:
        pass
    return w

def world_color(color, strength=1.0):
    w = _world()
    bg = next(n for n in w.node_tree.nodes if n.type == 'BACKGROUND')
    bg.inputs['Color'].default_value = (*color, 1)
    bg.inputs['Strength'].default_value = strength

def world_hdri(path, strength=1.0, rotation_deg=0.0):
    w = _world()
    nt = w.node_tree
    bg = next(n for n in nt.nodes if n.type == 'BACKGROUND')
    env = nt.nodes.new('ShaderNodeTexEnvironment')
    env.image = bpy.data.images.load(path, check_existing=True)
    mapping = nt.nodes.new('ShaderNodeMapping')
    coord = nt.nodes.new('ShaderNodeTexCoord')
    mapping.inputs['Rotation'].default_value[2] = math.radians(rotation_deg)
    nt.links.new(coord.outputs['Generated'], mapping.inputs['Vector'])
    nt.links.new(mapping.outputs['Vector'], env.inputs['Vector'])
    nt.links.new(env.outputs['Color'], bg.inputs['Color'])
    bg.inputs['Strength'].default_value = strength

# ---------- render ----------
def render_setup(engine='CYCLES', samples=128, resolution=(1920, 1080), exposure=0.0, try_gpu=True):
    sc = bpy.context.scene
    sc.render.resolution_x, sc.render.resolution_y = resolution
    sc.render.resolution_percentage = 100
    if engine == 'EEVEE':
        sc.render.engine = 'BLENDER_EEVEE_NEXT' if (4, 2, 0) <= V < (5, 0, 0) else 'BLENDER_EEVEE'
        sc.eevee.taa_render_samples = samples
    else:
        sc.render.engine = 'CYCLES'
        sc.cycles.samples = samples
        sc.cycles.use_denoising = True
        if try_gpu:
            _enable_gpu(sc)
    for vt in ('AgX', 'Filmic'):
        try:
            sc.view_settings.view_transform = vt
            break
        except TypeError:
            continue
    sc.view_settings.exposure = exposure

def _enable_gpu(sc):
    try:
        prefs = bpy.context.preferences.addons['cycles'].preferences
    except KeyError:
        return
    for dev in ('OPTIX', 'CUDA', 'HIP', 'METAL', 'ONEAPI'):
        try:
            prefs.compute_device_type = dev
            prefs.get_devices()
            gpus = [d for d in prefs.devices if d.type != 'CPU']
            if gpus:
                for d in prefs.devices:
                    d.use = True
                sc.cycles.device = 'GPU'
                print("[render] GPU:", dev)
                return
        except Exception:
            continue
    print("[render] CPU")

def glare(threshold=1.0):
    """Bloom on emissive parts. Compositor API changed in 5.0; skips gracefully if it fails."""
    sc = bpy.context.scene
    try:
        if V >= (5, 0, 0):
            ng = bpy.data.node_groups.new("Compositing", 'CompositorNodeTree')
            ng.interface.new_socket("Image", in_out='OUTPUT', socket_type='NodeSocketColor')
            sc.compositing_node_group = ng
            rl = ng.nodes.new('CompositorNodeRLayers')
            out = ng.nodes.new('NodeGroupOutput')
        else:
            sc.use_nodes = True
            ng = sc.node_tree
            rl = next((n for n in ng.nodes if n.type == 'R_LAYERS'), None) or ng.nodes.new('CompositorNodeRLayers')
            out = next((n for n in ng.nodes if n.type == 'COMPOSITE'), None) or ng.nodes.new('CompositorNodeComposite')
        g = ng.nodes.new('CompositorNodeGlare')
        for attr, val in (("glare_type", 'BLOOM'), ("glare_type", 'FOG_GLOW'), ("threshold", threshold)):
            try:
                setattr(g, attr, val)
                if attr == "glare_type":
                    break
            except Exception:
                continue
        if "Threshold" in g.inputs:
            g.inputs["Threshold"].default_value = threshold
        ng.links.new(rl.outputs['Image'], g.inputs['Image'])
        ng.links.new(g.outputs['Image'], out.inputs[0])
        return True
    except Exception as e:
        print("[glare] skipped:", e)
        return False

def render_to(path, resolution=None, samples=None):
    sc = bpy.context.scene
    if resolution:
        sc.render.resolution_x, sc.render.resolution_y = resolution
    if samples:
        if sc.render.engine == 'CYCLES':
            sc.cycles.samples = samples
        else:
            sc.eevee.taa_render_samples = samples
    sc.render.image_settings.file_format = 'PNG'
    sc.render.filepath = path
    bpy.ops.render.render(write_still=True)
    print("[render] ->", path)

def save_blend(path):
    bpy.ops.wm.save_as_mainfile(filepath=path)
```

`build_scene.py` structure:
```python
import bpy, sys, os, math, random
sys.path.insert(0, os.path.join(os.path.dirname(os.path.abspath(__file__)), "lib"))
from blender_helpers import *

# ===== PARAMETERS: everything a person would tweak lives here =====
SEED = 1
REF = "ref/reference.jpg"
RES = (1080, 1350)          # same aspect ratio as the reference (from analyze)
# counts, sizes, colors (hex from the palette), light energies, camera…
# ===================================================================

random.seed(SEED)
clear_scene()
# 1. materials   2. blockout geometry   3. detail   4. lights + world
# 5. camera (+ reference_overlay)   6. render_setup (+ glare if bright sources)
```
Rules that separate a professional result from an amateur one:
- **Real-world scale, in meters.** Lights, DOF and bevels all depend on it.
- **Blockout first.** Get the big shapes, camera and key light right, then render and compare. Only add detail after the composition matches. Detail can't save a wrong camera.
- **Merge repeated small parts** (leaves, bulbs, screws) into one mesh with bmesh (`orient()` + `bmesh.ops.create_*`), or use collection instances or Geometry Nodes. Never create thousands of separate objects.
- **Variation.** Randomize scale, rotation and color slightly (a few percent) on repeated items. Perfect repetition reads as CG.
- **Bevel every hard edge** (`bevel()`). Real objects catch a highlight on their edges.
- **Imperfection.** Vary roughness slightly between objects. Avoid pure black (< #0a0a0a) and pure white (> #f5f5f5) albedos.
- **Motivated lighting.** Every light should correspond to a source that exists in the image or just outside the frame. Practical lights in the frame get an emissive mesh plus a real light nearby, because an emissive mesh alone barely lights the scene in EEVEE.
- **Deterministic.** Fixed seed. The script rebuilds everything from scratch on every run.
- Give every object a clear name, and group objects into collections (Props, Lights, Environment…).

## 4. Camera matching

1. Set the render resolution to the reference's aspect ratio.
2. Estimate the focal length (§2), and use `fov_to_lens()` if you can estimate the horizontal FOV.
3. Place the camera at the estimated height, aim it at the subject's visual center, and render.
4. Compare the silhouettes. If the subject's edges and the horizon don't line up with the reference, adjust in this order: **pitch/target → height → distance → focal length.** Lens and distance trade off against each other: a longer lens with more distance keeps the subject's size but flattens the perspective.
5. `reference_overlay(cam, REF)` lets the user see the reference through the camera in Blender's camera view (Numpad 0) and nudge it by hand.
6. For architecture with clear straight lines, recommend **fSpy** (a free camera-matching tool with a Blender importer) for an exact match.

## 5. Render → compare → fix (the loop)

Copy this to `tools/image_check.py`. It runs inside Blender's bundled Python, so there's nothing to install:

```python
# image_check.py: run with Blender's own Python (numpy is bundled, no installs needed)
#   blender -b --python image_check.py -- analyze ref.jpg
#   blender -b --python image_check.py -- compare ref.jpg render.png side_by_side.png
import bpy, sys, json
import numpy as np

def load(path, size=None):
    img = bpy.data.images.load(path, check_existing=False)
    if size:
        img.scale(*size)
    w, h = img.size
    px = np.empty(w * h * 4, dtype=np.float32)
    img.pixels.foreach_get(px)
    return px.reshape(h, w, 4)[:, :, :3], (w, h)   # sRGB values, rows bottom-up

def stats(a):
    lum = 0.2126 * a[..., 0] + 0.7152 * a[..., 1] + 0.0722 * a[..., 2]
    h, w = lum.shape
    regions = {  # rows are bottom-up
        "top_left": lum[h // 2:, :w // 2], "top_right": lum[h // 2:, w // 2:],
        "bottom_left": lum[:h // 2, :w // 2], "bottom_right": lum[:h // 2, w // 2:],
        "center": lum[h // 4:3 * h // 4, w // 4:3 * w // 4],
    }
    rng = np.random.default_rng(0)
    flat = a.reshape(-1, 3)
    s = flat[rng.choice(len(flat), min(5000, len(flat)), replace=False)]
    c = s[rng.choice(len(s), 6, replace=False)]
    for _ in range(20):
        lab = ((s[:, None, :] - c[None]) ** 2).sum(-1).argmin(1)
        c = np.array([s[lab == k].mean(0) if (lab == k).any() else c[k] for k in range(len(c))])
    share = np.bincount(lab, minlength=len(c)) / len(s)
    palette = [{"hex": "#%02x%02x%02x" % tuple(int(round(min(1, max(0, v)) * 255)) for v in c[k]),
                "share": round(float(share[k]), 3)} for k in share.argsort()[::-1]]
    return {
        "mean_luminance": round(float(lum.mean()), 3),
        "p5_p50_p95": [round(float(np.percentile(lum, p)), 3) for p in (5, 50, 95)],
        "clipped_white_pct": round(float((lum > 0.98).mean() * 100), 2),
        "crushed_black_pct": round(float((lum < 0.02).mean() * 100), 2),
        "saturation_mean": round(float((a.max(-1) - a.min(-1)).mean()), 3),
        "regions_luminance": {k: round(float(v.mean()), 3) for k, v in regions.items()},
        "palette": palette,
    }

args = sys.argv[sys.argv.index("--") + 1:]
if args[0] == "analyze":
    a, (w, h) = load(args[1])
    print(json.dumps({"size": [w, h], "aspect": round(w / h, 4), **stats(a)}, indent=2))
elif args[0] == "compare":
    ren, (w, h) = load(args[2])
    ref, _ = load(args[1], size=(w, h))
    rs, ns = stats(ref), stats(ren)
    diff = {
        "mean_luminance_delta": round(ns["mean_luminance"] - rs["mean_luminance"], 3),
        "region_deltas": {k: round(ns["regions_luminance"][k] - rs["regions_luminance"][k], 3)
                          for k in rs["regions_luminance"]},
        "saturation_delta": round(ns["saturation_mean"] - rs["saturation_mean"], 3),
        "reference_palette": rs["palette"], "render_palette": ns["palette"],
    }
    side = np.concatenate([ref, ren], axis=1)
    rgba = np.concatenate([side, np.ones(side.shape[:2] + (1,), np.float32)], axis=-1)
    out = bpy.data.images.new("side_by_side", 2 * w, h)
    out.pixels.foreach_set(rgba.ravel())
    out.filepath_raw, out.file_format = args[3], 'PNG'
    out.save()
    print(json.dumps(diff, indent=2))
```

Each iteration:
```bash
blender -b --python build_scene.py -- --preview     # small and fast: ~50% resolution, 32–64 samples
blender -b --python tools/image_check.py -- compare ref/reference.jpg renders/iter_03.png renders/compare_03.png
```
(Have `build_scene.py` read `--preview` from `sys.argv` after `--` and switch to preview resolution and samples.)

Then **open the side-by-side image and look at it** (Read the PNG), together with the numbers:
- `mean_luminance_delta` beyond ±0.05: fix exposure or light energies first. In EEVEE, change the light energies rather than just the exposure, so that the bloom behaves correctly.
- A region delta beyond ±0.08: a light is in the wrong place, or one is missing.
- The palette is off: fix material base colors, or the light color temperature (a warm cast across everything comes from the lights, not the materials).
- `saturation_delta` beyond ±0.05: the lights are too saturated, or the albedos are.

Write a short critique in this order, and fix **only the top 3 issues** per iteration:
1. Composition and camera (silhouettes, horizon, framing)
2. Value structure (where it's bright and where it's dark, and the contrast)
3. Color (temperature, palette)
4. Materials (shininess, roughness, translucency)
5. Detail and density
6. Atmosphere (bloom, fog, DOF)

**Stop** when the 3–5 priorities from §2 match and the remaining differences are small, or after **5 iterations**. Then render the final at full resolution with 128–256 samples. Record the remaining differences in NOTES.md. Don't claim a match you haven't seen in a render.

## 6. Engine choice

- **Cycles**: photoreal, glass, caustics, accurate indirect light, practical lights. This is the default for photo references.
- **EEVEE**: stylized, toon, low-poly, motion graphics, or when render time matters. It gets close to Cycles for simple lighting.
- Emissive sources in the frame (screens, bulbs, neon): call `glare()` for bloom.
- If the scene will go to the **web** (Three.js / glTF), also follow the blender-to-web limits: Principled BSDF only, no procedural node setups (bake them), and lights that are recreated in JS. Tell the user which parts won't survive the export.

## 7. Version pitfalls (the helpers handle these, but keep them in mind for custom code)

| Change | Version | What to do |
|---|---|---|
| Principled inputs renamed (`Emission`→`Emission Color`, `Subsurface`→`Subsurface Weight`, `Specular`→`Specular IOR Level`, `Clearcoat`→`Coat Weight`, `Transmission`→`Transmission Weight`, `Sheen`→`Sheen Weight`) | 4.0 | `set_input()` accepts both names |
| Mesh auto smooth removed | 4.1 | Use a "Smooth by Angle" modifier, or `bpy.ops.object.shade_auto_smooth()` |
| EEVEE engine id `BLENDER_EEVEE_NEXT` | 4.2–4.5 | `render_setup('EEVEE')` picks the right one |
| EEVEE engine id back to `BLENDER_EEVEE` | 5.0 | ″ |
| `scene.node_tree` removed; the compositor is a node group (`scene.compositing_node_group`), and the Composite node is replaced by Group Output | 5.0 | `glare()` branches on the version. Verify it on the first run, since it skips itself if it fails |
| `material.use_nodes` / `world.use_nodes` deprecated (always on) | 5.0 | Set them inside try. Harmless |
| Legacy `action.fcurves` replaced by slotted actions | 5.0 | Prefer `keyframe_insert()` over touching fcurves |

Running scripts headless: `bpy.ops` calls that need a viewport or edit-mode context fail with `-b`. Prefer bmesh and the data API over operators.

## 8. Route B: AI image-to-3D

1. **Prepare the image.** One object, centered, on a plain background (remove the background first), with the whole object visible and soft even light. A 3/4 view works best. If multiple views exist, use them all.
2. **Generate.**
   - Hosted: Meshy, Tripo, Hyper3D Rodin. All accept an image and export GLB.
   - Open-source, local, needs a GPU: Hunyuan3D, TRELLIS.
   - If BlenderMCP is connected, it can call Hyper3D Rodin directly.
   - These services change often, so check current options and pricing when recommending one. The user signs up and runs the generation; you don't need their account.
3. **Import and clean up** (script it):
```python
bpy.ops.import_scene.gltf(filepath="hero.glb")
obj = bpy.context.selected_objects[0]
# real-world size: scale so the largest dimension matches the estimate from §2
s = TARGET_HEIGHT_M / max(obj.dimensions); obj.scale = (s, s, s)
bpy.ops.object.transform_apply(location=False, rotation=True, scale=True)
# origin to the bottom center, then put it on the floor
# triangles: AI meshes are often 300k–1M+; add a Decimate modifier (ratio 0.1–0.3) for scenes or web use
# check normals (recalculate outside), the material look, and texture resolution
```
4. **Check it against the reference** with the same compare loop. AI meshes usually need their materials fixed: the textures come with lighting baked in. Lower the contrast, and set roughness and metallic by hand.
5. Be honest about the limits: back sides are invented, thin parts (fingers, straps, text) are often broken, and the topology isn't suited to animation without retopology.

## 9. Deliverables

- `build_scene.py` (parametric, with comments), `scene.blend`, the final render, and `compare_final.png`.
- In the reply: the route used, a few lines on what matches, the remaining differences and how they could be closed, and which parameters to tweak for the most common changes (colors, density, light warmth, camera).
- Send the final render and the side-by-side so the user can judge the match themselves.