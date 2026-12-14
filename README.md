# Aula IA Pizarra Universal V1
Ejecuta `python -m http.server 8000` desde esta carpeta y abre http://localhost:8000.
Para GitHub Pages sube los archivos a la raíz del repositorio y activa Settings > Pages > Deploy from a branch > main / (root).
Carga local: botón Abrir, arrastrar archivos o pegar imágenes. Carga desde repositorio: coloca archivos en documents y abre `?doc=clase.html` o `?doc=clase.pdf`.
Guardar sesión exporta JSON; se puede reabrir. También hay guardado local IndexedDB. Exportar PDF abre impresión del navegador (Guardar como PDF); revisa la vista previa.
PDF.js requiere conexión a jsDelivr; PDF rasterizado. HTML estático saneado sin estilos ni scripts originales; MathJax local. No hay sincronización ni backend. No subas datos privados de alumnos a repositorios públicos. Versión piloto sin pruebas de navegador.
