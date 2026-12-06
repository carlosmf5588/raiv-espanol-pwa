# RAIV Español - PWA pública v14.2

La aplicación pública no contiene los textos privados de RAIV, el inventario de cartas de Despliegue, el Mazo de Misiones Imperiales ni las imágenes de las Cartas IA. Todo ese contenido permanece únicamente en el dispositivo.

**v14.2 no cambia el JSON privado ni el paquete privado de imágenes IA**, por lo que si ya importaste `RAIV_datos_privados_v12.json` y `RAIV_imagenes_IA_v1.zip`, no necesitas volver a importarlos.

## Cambios de v14.2

- **Nueva campaña limpia la misión anterior**: al iniciar una campaña se borra la misión seleccionada y cualquier reverso/evento revelado asociado, además del resto de estados temporales que ya se reiniciaban.
- Añade **Mantener pantalla encendida**, activado por defecto, en **Datos y mantenimiento → Pantalla durante la partida**.
- Cuando el navegador/iPadOS es compatible, RAIV solicita un Screen Wake Lock mientras la PWA está visible para evitar que el iPad se atenúe o bloquee por inactividad.
- Si RAIV pasa a segundo plano, el sistema libera el bloqueo; al volver a la app se solicita de nuevo automáticamente.
- El interruptor se guarda como preferencia del dispositivo y puede desactivarse para ahorrar batería.
- Mantiene todas las funciones de v14.1, incluidas las imágenes IA privadas debajo del texto de la carta.

## Actualización desde v14.1

1. Sustituye los archivos públicos del repositorio por los de `RAIV_v14_2_publica.zip`.
2. No vuelvas a importar el JSON privado ni el ZIP de imágenes si ya estaban instalados en ese dispositivo.
3. Si la PWA del iPad no refleja inmediatamente la nueva versión, abre una vez la URL de GitHub Pages en Safari, recárgala y vuelve a abrir la PWA desde la pantalla de inicio.

El ZIP de imágenes es privado y **no debe subirse al repositorio público**.
