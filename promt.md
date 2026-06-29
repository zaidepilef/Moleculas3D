Actúa como un Ingeniero de Software Experto y Quimiógrafo Clínico. Necesito que desarrolles una aplicación web (Single Page Application, todo en un único archivo HTML autocontenido con CSS y JavaScript vía CDN) diseñada para ejecutarse de forma local o en entornos OpenCode. La aplicación servirá como plataforma de visualización interactiva para una defensa de maestría titulada "Bioactividad de Productos Naturales y de Síntesis".

La aplicación debe cumplir estrictamente con los siguientes requisitos técnicos, estéticos, químicos y bioinformáticos:

1. ESTÉTICA Y ENTORNO VISUAL (Modo Presentación)
- El fondo de la pantalla debe ser estrictamente NEGRO (#000000) para resaltar las estructuras en salas de proyección.
- Interfaz moderna, minimalista y limpia, optimizada para scannability rápida durante la defensa.
- Controles de interfaz (botones, paneles laterales) de color gris oscuro translúcido con texto blanco y acentos sutiles de color azul neón o verde bioactivo.

2. ENTRADA DE DATOS (Múltiples Fuentes)
- Debe incluir un área de carga de archivos que soporte de manera nativa:
  a) Un archivo JSON con formato: [{"smiles": "CC1CCOC1=O", "nombre": "Alfa-metil-gamma-lactona", "descripcion": "Intermediario sintético clave..."}]
  b) Un archivo de Excel (.xlsx) o CSV con columnas explícitas tituladas: 'SMILES', 'Nombre' y 'Descripción'.
- Implementa una biblioteca de carga (como XLSX.js desde CDN) para parsear el archivo Excel directamente en el cliente.
- Añade una lista predefinida de ejemplo con 3 moléculas (ej. Resveratrol, Alfa-metil-gamma-lactona, Artemisinina) para poder probar la app inmediatamente si no se carga ningún archivo.

3. LÓGICA QUÍMICA INTEGRAL (RDKit.js)
- Importa la librería RDKit.js desde una CDN confiable (unpkg o cdnjs).
- El sistema debe procesar CUALQUIER tipo de SMILES válido (incluyendo estereoquímica R/S definida con @/@@, quiralidad axial, compuestos aromáticos complejos, e isómeros geométricos E/Z).
- RDKit debe encargarse de validar el SMILES. Si el SMILES es inválido, debe mostrar una alerta visual sutil sin romper la aplicación.
- RDKit debe generar las coordenadas tridimensionales embebidas (3D Conformer Generation) antes de pasarlo al visor, asegurando la representación tridimensional correcta de la geometría química.

4. VISUALIZACIÓN TRIDIMENSIONAL (3Dmol.js)
- Utiliza la biblioteca 3Dmol.js (vía CDN) para renderizar las moléculas en 3D interactivo.
- El canvas 3D debe tener un fondo transparente/negro con soporte para rotación, zoom y traslación táctil o con ratón.
- Estilos de renderizado configurables mediante botones: "Esferas y Varillas (Stick & Sphere)", "Líneas (Wireframe)", o "Espacio Lleno (CPK/Van der Waals)".
- Los átomos deben seguir la codificación internacional de colores CPK (Carbono = Gris/Negro, Oxígeno = Rojo, Nitrógeno = Azul, Hidrógeno = Blanco, etc.).

5. ANÁLISIS QUIMIOINFORMÁTICO (Filtros de Lipinski / Drug-likeness)
- Utilizando las funciones nativas de RDKit.js, el sistema debe calcular en tiempo real para cada molécula cargada los parámetros de la Regla de los Cinco de Lipinski:
  a) Peso Molecular (MW < 500 Da)
  b) Coeficiente de reparto octanol/agua estimado (LogP < 5)
  c) Donores de enlaces de Hidrógeno (HBD <= 5)
  d) Aceptores de enlaces de Hidrógeno (HBA <= 10)
- La aplicación debe desplegar estos datos numéricos en una pequeña tabla o cuadrícula (grid) y verificar automáticamente si el compuesto cumple o viola la regla (ej. indicando con un check verde o una alerta roja los límites).

6. DISTRIBUCIÓN DE PANTALLA (Dashboard de Maestría)
- PANEL IZQUIERDO (30% de ancho): Una lista interactiva tipo "scrolling" con los nombres de las moléculas cargadas. Al hacer clic en una molécula, se activa en la pantalla central.
- PANEL CENTRAL/PRINCIPAL (70% de ancho): Dividido en las siguientes secciones:
  - Superior (Área 3D): El contenedor 3D gigante interactivo con las moléculas rotando lentamente de forma automática (Auto-rotation toggle).
  - Inferior Izquierda (Metadata): Caja de texto elegante con el Nombre de la molécula, su Fórmula Molecular calculada automáticamente por RDKit, y la Descripción de su bioactividad.
  - Inferior Derecha (Farmacocinética): Panel visual dedicado a la Regla de Lipinski con los indicadores calculados dinámicamente.

Entrega el código completo, estructurado, comentado y listo para usar en un único bloque de código HTML que use enlaces CDN funcionales de RDKit.js, 3Dmol.js y XLSX.js. No dejes marcadores de posición (placeholders) ni funciones vacías; todo debe ser 100% funcional desde el primer segundo.
