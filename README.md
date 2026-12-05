# Visual & Video Pipeline Toolkit 🎬🎨

Conjunto de utilidades, plantillas y scripts de automatización diseñados para agilizar la producción de **piezas gráficas** (carruseles, banners promocionales y adaptaciones de formato) y la **edición/procesamiento de vídeo** para redes sociales y medios digitales.

---

## 🎯 Propósito del proyecto

En flujos diarios de creación de contenido visual y audiovisual, gran parte del tiempo operativo se invierte en tareas repetitivas: adaptar relaciones de aspecto, normalizar volúmenes, exportar lotes de imágenes para distintos canales y mantener la consistencia tipográfica y de márgenes seguros.

Este repositorio centraliza herramientas ligeras de línea de comandos y plantillas reutilizables para estandarizar entregas, reducir errores manuales y acelerar los tiempos de exportación.

---

## 📂 Estructura del repositorio

```text
visual-video-pipeline-toolkit/
├── video-scripts/
│   ├── resize_social.sh        # Conversión de vídeo a 9:16, 4:5, 1:1 y 16:9 con FFmpeg
│   ├── normalize_audio.sh      # Normalización de sonoridad (LUFS) para plataformas sociales
│   └── burn_subtitles.sh       # Incrustación de subtítulos SRT/ASS con estilos personalizados
├── graphic-templates/
│   ├── carousel-grid/          # Guías y plantillas base para carruseles (1080x1350 / 1080x1080)
│   ├── safe-zones/             # Superposiciones de zona segura para Reels, TikTok y Stories
│   └── batch_export.py         # Redimensionado y optimización por lotes de piezas estáticas
├── docs/
│   └── export-standards.md     # Guía rápida de resoluciones, bitrates y perfiles de color
├── .gitignore
├── LICENSE
└── README.md
# visual-video-pipeline-toolkit