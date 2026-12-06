# Blender Skills for Claude Code

Two [Claude Code](https://claude.com/claude-code) skills for going from a reference image to an interactive 3D web page:

| Skill | What it does |
|---|---|
| [`image-to-blender`](image-to-blender/SKILL.md) | Recreate a reference image (photo, render, concept art) as a Blender scene: analyze the image → write one parametric `bpy` script → render → compare against the reference → fix → repeat. Includes a version-safe helper library (Blender 4.0–5.x) and an image analyze/compare tool. |
| [`blender-to-web`](blender-to-web/SKILL.md) | Put a Blender model on a web page with Three.js: prep the `.blend`, export glTF/`.glb`, and generate a working viewer page. |

Used together in [christmas-tree-web](https://github.com/viviannnl/christmas-tree-web): a Blender-generated Christmas tree turned into a gesture-controlled Three.js page.

## 两个 Claude Code skill：从参考图到可交互的 3D 网页

- **image-to-blender**：照一张参考图，用 Blender Python 脚本把场景做出来，渲染后和参考图对比，一轮轮改到像为止。
- **blender-to-web**：把 Blender 模型导出成 .glb，放进 Three.js 网页。

## Install / 安装

```bash
git clone https://github.com/viviannnl/blender-skills.git
mkdir -p ~/.claude/skills
cp -r blender-skills/image-to-blender blender-skills/blender-to-web ~/.claude/skills/
```

Then just ask Claude Code something like "recreate this photo in Blender and put it on a web page".
装好后直接对 Claude Code 说「照这张图在 Blender 里做出来，然后放到网页上」就会用到。

## Credits

`blender-to-web` is based on Soft8Soft's tutorial *Making 3D web apps with Blender and Three.js* and its MIT-licensed starter project [Soft8Soft/threejs-blender-template](https://github.com/Soft8Soft/threejs-blender-template).
