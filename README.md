<h1 align="center">Pymol - Molecular Visualization and Rendering on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-f59e0b?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>Pymol - molecular visualization, ray tracing, Python scripting, structural analysis</i></p>

<p align="center"><img src="./assets/cover.png" alt="Pymol on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Setup Button</h2>

<p align="center">
  <a href="https://alicesystems66.github.io/pymol/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Pymol

Pymol is a molecular visualization system from Schrödinger for Windows. It renders structures with ray tracing and exposes a Python scripting layer for structural analysis, letting researchers load, inspect, and export protein and small-molecule data.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or higher |
| RAM | 4 GB | 16 GB |
| GPU | OpenGL 2.1 capable | OpenGL 3.3 with dedicated VRAM |
| Storage | 500 MB free | 2 GB free for session and render scratch |
| Python | Bundled interpreter | External Python 3.9+ for headless scripts |

## Recipes

### Recipe 1: Load a PDB structure and color by chain

Open a downloaded structure and give each chain a distinct color for clarity.
​
1. Choose **File > Open** and select your `.pdb` or `.cif` file.
2. In the object panel, click the entry to select it.
3. Run `color red, chain A` then `color blue, chain B` in the command line.

**Gotcha:** Chain IDs are case-sensitive, so `chain a` will not match `chain A`.

### Recipe 2: Render a publication-quality image with ray tracing

Produce a high-resolution ray-traced PNG for a figure.

1. Set the view with the mouse, then type `bg_color white` and `ray 2400, 1800`.
2. Wait for the ray trace to finish in the viewport.
3. Choose **File > Export Image As > PNG** and save.

**Gotcha:** Ray tracing at high resolution can exhaust RAM on large assemblies; lower the pixel count if it stalls.

### Recipe 3: Select a binding-site pocket by distance

Isolate residues within a set distance of a ligand.

1. Select the ligand with `select lig, resn LIG`.
2. Run `select pocket, byres all within 4 of lig`.
3. Show the selection with `show sticks, pocket`.

**Gotcha:** Use the three-letter residue name from your file, not the ligand's common name.

### Recipe 4: Align two structures and inspect the RMSD

Superpose a query model onto a reference and read the deviation.

1. Load both structures via **File > Open**.
2. Run `align query, reference` in the command line.
3. Read the reported RMSD and atom count in the text output.

**Gotcha:** `align` uses sequence matching and fails on chains with no shared sequence; use `super` for close structural homologs.

### Recipe 5: Run a headless Python script from the command line

Batch-process structures without opening the full GUI.

1. Write a `.py` script that loads a file and calls `cmd.save`.
2. Open Command Prompt and run `pymol -cq script.py`.
3. Check the output directory for the generated files.

**Gotcha:** The `-cq` flags suppress the GUI and splash; omit `-c` if you need the viewer to appear.

### Recipe 6: Save and reload a session file

Preserve object states, selections, and camera for later work.

1. Arrange your scene and selections.
2. Choose **File > Save Session As** and save a `.pse` file.
3. Reopen it with **File > Open** to restore the exact state.

**Gotcha:** A `.pse` stores paths to source files, so moving the original `.pdb` files breaks reloads.

## FAQ

### How do I change the background color for a render?

Type `bg_color` followed by a color name or hex value in the command line, then ray trace. The setting persists in the session until changed.
​
### Can Pymol open mmCIF files from the Protein Data Bank?

Yes. Use **File > Open** and select the `.cif` file, or run `fetch` with the PDB ID to download and load the current mmCIF entry directly.
​
### How do I export a movie instead of a still image?

Build a frame sequence with `mset` and `mdo`, then use **File > Export Movie As** to write an MPEG or PNG sequence. Frame rate is set in the movie panel.

### Why does my surface calculation appear incomplete?

Large structures may need the surface recomputed at higher quality. Run `set surface_quality, 2` then `rebuild` to regenerate the surface mesh.

## Notes

Pymol is a product of Schrödinger, LLC. Windows, Python, and the Protein Data Bank are acknowledged as trademarks or services of their respective owners. Feature availability and file-format support may differ between Pymol builds.

<!-- m:954ce2ecd8 -->
