<h1 align="center">Foundry Katana 7 - Node-Based Look Development and Lighting for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2563eb?style=flat" alt="Version 2026.1"></p>
​
<p align="center"><i>Foundry Katana 7 - look development, lighting tool, node-based workflow, shader authoring</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Foundry Katana 7 on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🛠️ Quick Setup for Windows</h2>

<p align="center">
  <a href="https://tarun-cook.github.io/foundry-katana-7/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* Katana 7 is a look development and lighting tool built around a node graph.
* On day one you open a scene, build a shader network, and drop in lights.
* After you press Go, the Viewer renders your lighting setup in the current scene.

## First 3 clicks

1. Click **File > Open** and pick a sample scene from the Getting Started folder.
2. Press **Tab** in the Node Graph and type `Material` to create your first shader node.
3. Click **Viewer > Render** in the toolbar (or press **F5**) to see the result.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New scene |
| Ctrl+O | Open scene |
| Ctrl+S | Save scene |
| Ctrl+Shift+S | Save scene as |
| Tab | Open node creation menu |
| F5 | Render current view |
| F6 | Pause or resume render |
| F | Frame selected nodes in the graph |
| A | Frame all nodes in the graph |
| Ctrl+D | Duplicate selected nodes |

## Next steps

* **Light rigs** - Add a second light node and adjust its intensity to compare lighting setups.
* **Shader templates** - Save your material network as a template for reuse across shots.
* **Render output** - Point the output path to a project folder and render a full-resolution frame.

## FAQ

### How do I connect a material to a light in the node graph?
Drag the material output port onto the light's input port, or use the connection menu on the port itself.

### Can I reuse a shader network across multiple scenes?
Yes, select the nodes and save them as a template, then insert the template into any open scene.

### Where do I set the resolution before rendering?
Open the Render settings from the Viewer toolbar and set the width and height there.

## Notes
​
Foundry Katana is a trademark of Foundry. This page is a quick-start reference for Katana 7 on Windows and is not affiliated with Foundry.

<!-- m:03487eee3f -->
