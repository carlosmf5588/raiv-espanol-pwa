# RAIV Español - PWA pública v14.3

La aplicación pública no contiene los textos privados de RAIV, el inventario de cartas de Despliegue, el Mazo de Misiones Imperiales ni las imágenes de las Cartas IA. Todo ese contenido permanece únicamente en el dispositivo.

**v14.3 no cambia el JSON privado ni el paquete privado de imágenes IA**, por lo que si ya importaste `RAIV_datos_privados_v12.json` y `RAIV_imagenes_IA_v1.zip`, no necesitas volver a importarlos.

## Cambios de v14.3

- **Wake Lock más estricto en iPad**: cuando RAIV deja de estar visible, la app libera explícitamente el bloqueo de pantalla en vez de depender únicamente de que iPadOS/WebKit lo haga automáticamente.
- Al volver a RAIV, la app solicita de nuevo el bloqueo si **Mantener pantalla encendida** sigue activado.
- También se libera explícitamente al abandonar/ocultar la página (`pagehide`).
- Mantiene sin cambios el resto de funciones de v14.2, incluido el reinicio completo de misión al crear campaña.

## Actualización desde v14.2

1. Sustituye los archivos públicos del repositorio por los de `RAIV_v14_3_publica.zip`.
2. No vuelvas a importar el JSON privado ni el ZIP de imágenes si ya estaban instalados en ese dispositivo.
3. Si la PWA del iPad no refleja inmediatamente la nueva versión, abre una vez la URL de GitHub Pages en Safari, recárgala y vuelve a abrir la PWA desde la pantalla de inicio.

El ZIP de imágenes es privado y **no debe subirse al repositorio público**.
