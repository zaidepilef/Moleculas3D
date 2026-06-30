# Moleculas3D

Dashboard interactivo de visualización molecular 3D con análisis de la Regla de los Cinco de Lipinski (drug-likeness) y resolución de nombres IUPAC.

![Magister en Bioactividad — Angelica Ulloa](magister_angelica_ulloa.png)

*Magister en Bioactividad — Angelica Ulloa, autora intelectual de la aplicación.*

Desarrollado para la defensa de tesis del programa **Magister en Bioactividad** sobre *Bioactividad de Productos Naturales y de Síntesis*.

## Características

- **Visor molecular 3D** impulsado por [3Dmol.js](https://3dmol.csb.pitt.edu/) con tres estilos de renderizado: esferas y varillas, líneas (wireframe) y CPK (espacio lleno)
- **Auto-rotación** toggle para giro continuo de la molécula
- **Análisis de la Regla de Lipinski** — calcula PM, LogP, HBD y HBA usando [RDKit.js](https://github.com/rdkit/rdkit-js)
- **Resolución de nombres IUPAC** — tres niveles de respaldo: propiedad nativa de RDKit → API REST de PubChem → servicio web CACTUS NIH
- **Múltiples fuentes de moléculas**:
  - 9 ejemplos incluidos (resveratrol, artemisinina, testosterona, aspirina, etc.)
  - Carga de archivos personalizados mediante arrastrar-soltar o selector de archivos
- **Formatos soportados**: JSON, XLSX (Excel), CSV
- **Consola de errores** — panel de depuración que captura errores JS, problemas de RDKit y fallos de red
- **Tema oscuro** optimizado para proyección en presentaciones de defensa

## Cómo usar

1. **Abre `index.html`** en cualquier navegador moderno con soporte WebGL.

   > **Nota:** Al ejecutar via `file://` algunos navegadores bloquean peticiones cross-origin para los servicios de nombres IUPAC. Para funcionalidad completa, sirve el archivo con un servidor HTTP estático:
   > ```sh
   > python -m http.server 8000
   > # o
   > npx serve
   > ```

2. Espera a que RDKit.js (WebAssembly) se inicialice — se muestra un spinner de carga.
3. Haz clic en **"Cargar ejemplos"** para cargar las moléculas incluidas, o arrastra y suelta un archivo JSON/XLSX/CSV en el área de carga.
4. Haz clic en una molécula de la barra lateral izquierda para visualizarla en 3D.
5. Usa la barra de control inferior para cambiar el estilo de renderizado o activar/desactivar la auto-rotación.
6. El panel de información muestra el nombre, fórmula, nombre IUPAC, SMILES, descripción y el análisis de Lipinski.

## Formatos de archivo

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
Nombres de campo aceptados: `smiles`/`SMILES`, `nombre`/`Nombre`/`name`, `descripcion`/`Descripción`/`description`.

### Excel (XLSX)
Se lee la primera hoja. Columnas esperadas: `smiles` (requerido), `nombre`/`name`, `descripcion`/`description`.

### CSV
La primera línea debe contener los encabezados. Se requiere una columna que contenga la palabra `smiles` (sin distinción de mayúsculas). Columnas opcionales para `nombre`/`name` y `descripcion`/`description`.

## Dependencias

Todas se cargan desde CDNs en tiempo de ejecución — no requieren instalación.

| Librería | Versión | CDN | Propósito |
|---|---|---|---|
| [RDKit.js](https://github.com/rdkit/rdkit-js) | 2025.3.4-1.0.0 | `unpkg.com` | Parseo de SMILES, conformadores 3D, descriptores |
| [3Dmol.js](https://3dmol.csb.pitt.edu/) | 2.4.1 | `cdnjs.cloudflare.com` | Visor molecular 3D con WebGL |
| [SheetJS / XLSX](https://sheetjs.com/) | 0.18.5 | `cdnjs.cloudflare.com` | Parseo de archivos Excel |

## Estructura del proyecto

```
Moleculas3D/
├── index.html                   # Aplicación single-page (HTML + CSS + JS)
├── ejemplos.json                # 9 moléculas de ejemplo incluidas
├── magister_angelica_ulloa.png  # Foto de presentación de tesis
├── README.md                    # Documentación en inglés
└── README.es.md                 # Este archivo
```

## Personalización

Para añadir o modificar los ejemplos incluidos, edita `ejemplos.json`. Cada entrada requiere:
- `smiles` — cadena SMILES válida
- `nombre` — nombre a mostrar
- `descripcion` — descripción de la bioactividad

## Compatibilidad de navegadores

Requiere un navegador con soporte **WebGL** y **WASM** (WebAssembly). Probado en Chrome, Firefox, Edge y Safari.

## Autores

- **Angelica Ulloa** — Autora intelectual, candidata a Magister en Bioactividad
- **Felipe Diaz** — Desarrollo de software — `fel.di.rod@gmail.com`

## Licencia

Este proyecto es de uso académico como parte de una tesis de maestría.
