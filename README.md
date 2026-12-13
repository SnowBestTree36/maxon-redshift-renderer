<h1 align="center">Maxon Redshift Renderer - GPU Production Renderer for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-dc2626?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><i>Maxon Redshift Renderer - GPU rendering, biased engine, ACEScg color, out-of-core geometry</i></p>

<p align="center"><img src="./assets/cover.png" alt="Maxon Redshift Renderer on Windows, reference page banner" width="100%"></p>

<h2 align="center">Setup and Launch</h2>

<p align="center">
  <a href="https://snowbesttree36.github.io/maxon-redshift-renderer/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds
​
* GPU-accelerated renderer with biased and unbiased modes for production 3D work.
* Load a scene, point Redshift at your GPU, and hit render.
* Expect fast previews first, then final frames at your chosen sample count.
​
## First 3 clicks

1. Open your host app (Cinema 4D, Maya, or Blender) and pick Redshift from the renderer dropdown.
2. Click Render > Render Active View or press the IPR button to start the interactive preview window.
3. Adjust samples and GI in the Redshift Render Settings panel, then press Render to final output.

## Keyboard shortcuts
​
| Shortcut | Action |
| --- | --- |
| Ctrl+N | New scene in the host application |
| Ctrl+S | Save current scene |
| Ctrl+Shift+R | Start interactive preview render (IPR) |
| Ctrl+R | Render current frame to file |
| Ctrl+Shift+S | Open Redshift render settings |
| F5 | Refresh IPR viewport |
| F9 | Render single frame |
| Shift+F9 | Render animation sequence |
| Ctrl+Shift+C | Open Redshift camera settings |
| Ctrl+L | Toggle render log window |

## Next steps

* **Out-of-core geometry** - Enable out-of-core in Redshift settings to render scenes bigger than VRAM.
* **ACEScg color pipeline** - Switch your color space to ACEScg for consistent studio-wide output.
* **AOV setup** - Add render passes for compositing in the Redshift AOV manager.

## FAQ

### Does Redshift need a specific GPU brand?

Redshift renders on NVIDIA and AMD GPUs, but check the current compatibility list before you buy hardware.
​
### Can Redshift render across multiple GPUs?

Yes, enable multiple devices in the Redshift preferences to distribute rendering across all installed GPUs.

### Does Redshift work with the host app's material nodes?

Redshift ships its own node-based material system and also supports host-native materials through conversion.

## Notes

Maxon Redshift is a trademark of Maxon Computer GmbH. Windows is a trademark of Microsoft Corporation. Feature names and shortcut bindings may differ by host application and Redshift release version.

<!-- m:f0ef87d3c4 -->
