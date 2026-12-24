# FIXUL STUDIO

Editor creativo de fotografía y vídeo para **Android y PC**, con interfaz moderna en verde.

## Prototipo actual

La primera versión es una aplicación web estática que funciona desde el navegador:

- Importación local de imágenes, vídeos y audio.
- Vista previa de vídeo con **Play, Pausa, Detener y silencio**.
- Línea de tiempo inicial con clip importado.
- Ajustes de brillo, contraste, saturación y desenfoque.
- Filtros blanco y negro, sepia y color vívido.
- Volteo horizontal.
- Mini caja de herramientas con comandos escritos.
- Diseño adaptable a pantallas móviles y escritorio.

Los archivos seleccionados se procesan localmente en el navegador. No se suben ni publican.

## Ejecutar

Abre `index.html` en un navegador moderno. También puedes activar GitHub Pages desde **Settings → Pages** y seleccionar la rama `main` y la carpeta `/(root)`.

## Novedades de la versión 2\n\n- Selector de formato horizontal 16:9, vertical 9:16 y cuadrado 1:1.\n- Vista previa que adapta el lienzo al formato elegido.\n- Marca de agua FIXEL configurable: mostrar/ocultar, opacidad y posición en las cuatro esquinas.\n- La marca FIXEL se muestra como superposición en la vista previa. Aún no se incrusta en un archivo exportado porque el motor de exportación está pendiente.\n\n## Estado honesto del desarrollo

Las herramientas multipista, capas, texto superpuesto, stickers, transiciones, keyframes, chroma key, máscaras, IA y exportación final todavía están pendientes. La interfaz las identifica como próximas funciones; no están simuladas como si ya funcionaran.

## Estructura

```
fixul-studio/
├── index.html
├── README.md
└── src/
    ├── app.js
    └── styles.css
```

## Próximos hitos

1. Edición real de clips en varias pistas.
2. Texto, imágenes superpuestas y audio en timeline.
3. Transiciones y keyframes.
4. Renderizado y exportación de vídeo.
5. Herramientas de fotografía por capas.
6. Funciones de IA conectadas a servicios reales.

## Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulta `LICENSE`.
