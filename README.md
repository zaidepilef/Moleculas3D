# Moleculas3D

Interactive 3D molecular visualization dashboard with Lipinski Rule-of-Five drug-likeness analysis and IUPAC name resolution.

![Magister en Bioactividad — Angelica Ulloa](magister_angelica_ulloa.png)

*Magister en Bioactividad — Angelica Ulloa, intellectual author of the application.*

Built for the thesis defense of the **Magister en Bioactividad** program on *Bioactividad de Productos Naturales y de Síntesis*.

## Features

- **3D molecular viewer** powered by [3Dmol.js](https://3dmol.csb.pitt.edu/) with three rendering styles: stick & sphere, wireframe (lines), and CPK (space-filling)
- **Auto-rotation** toggle for continuous molecule spinning
- **Lipinski Rule-of-Five** analysis — computes MW, LogP, HBD, and HBA using [RDKit.js](https://github.com/rdkit/rdkit-js)
- **IUPAC name resolution** — three-tier fallback: RDKit built-in property → PubChem REST API → CACTUS NIH web service
- **Multiple molecule sources**:
  - 9 built-in examples (resveratrol, artemisinin, testosterone, aspirin, etc.)
  - Upload custom files via drag-and-drop or file picker
- **File format support**: JSON, XLSX (Excel), CSV
- **Error logging console** — toggleable debug panel that captures JS errors, RDKit issues, and network failures
- **Dark theme** optimized for projection/defense presentation rooms

## Usage

1. **Open `index.html`** in any modern browser with WebGL support.

   > **Note:** Running via `file://` may block cross-origin requests for IUPAC name services. For full functionality, serve the file with any static HTTP server:
   > ```sh
   > python -m http.server 8000
   > # or
   > npx serve
   > ```

2. Wait for RDKit.js (WebAssembly) to initialize — a loading spinner is shown.
3. Click **"Cargar ejemplos"** to load the built-in molecules, or drag-and-drop a JSON/XLSX/CSV file onto the upload area.
4. Click a molecule in the left sidebar to view it in 3D.
5. Use the bottom control bar to switch rendering styles or toggle auto-rotation.
6. The info panel displays the molecule name, formula, IUPAC name, SMILES, description, and Lipinski analysis.

## File Formats

### JSON
```json
[
  {
    "smiles": "Oc1ccc(cc1)/C=C/c2ccc(O)cc2O",
    "nombre": "Resveratrol",
    "descripcion": "Polifenol natural antioxidante..."
  }
]
```
Accepted field names: `smiles`/`SMILES`, `nombre`/`Nombre`/`name`, `descripcion`/`Descripción`/`description`.

### Excel (XLSX)
First sheet is read. Expected columns: `smiles` (required), `nombre`/`name`, `descripcion`/`description`.

### CSV
First line must be headers. A column containing the word `smiles` (case-insensitive) is required. Optional columns for `nombre`/`name` and `descripcion`/`description`.

## Dependencies

All loaded at runtime from CDNs — no installation required.

| Library | Version | CDN | Purpose |
|---|---|---|---|
| [RDKit.js](https://github.com/rdkit/rdkit-js) | 2025.3.4-1.0.0 | `unpkg.com` | SMILES parsing, 3D conformers, descriptors |
| [3Dmol.js](https://3dmol.csb.pitt.edu/) | 2.4.1 | `cdnjs.cloudflare.com` | WebGL 3D molecular viewer |
| [SheetJS / XLSX](https://sheetjs.com/) | 0.18.5 | `cdnjs.cloudflare.com` | Excel file parsing |

## Project Structure

```
Moleculas3D/
├── index.html                   # Single-page application (HTML + CSS + JS)
├── ejemplos.json                # 9 built-in example molecules
├── magister_angelica_ulloa.png  # Thesis presentation photo
├── README.md                    # This file
└── README.es.md                 # Documentación en español
```

## Customization

To add or modify the built-in examples, edit `ejemplos.json`. Each entry requires:
- `smiles` — valid SMILES string
- `nombre` — display name
- `descripcion` — bioactivity description

## Browser Compatibility

Requires a browser with **WebGL** support and **WASM** (WebAssembly). Tested on Chrome, Firefox, Edge, and Safari.

## Authors

- **Angelica Ulloa** — Intellectual author, Magister en Bioactividad thesis candidate
- **Felipe Diaz** — Software development — `fel.di.rod@gmail.com`

## License

This project is for academic use as part of a Master's thesis.
