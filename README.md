# Ruta B
Aplicación web independiente para practicar el permiso B español. 40 preguntas originales de muestra, no oficiales. No reproduce vídeos del examen. Adaptación por reglas, ranking y progreso locales; no hay servidor, cuentas ni IA generativa.

## Publicar
Crea un repositorio público en github.com/new, sube todos los archivos de esta carpeta a la raíz, y activa Settings > Pages > Deploy from a branch > main > / (root). Abre la URL que aparece en Pages.

## Ampliar
Edita preguntas.js: cada fila contiene pregunta, respuesta correcta, dos distractores y explicación. Mantén identificadores estables (no reordenes filas existentes). Revisa las preguntas con normativa vigente antes de publicar. Actualiza el nombre de caché en sw.js al modificar archivos.

## Fuentes de consulta
- https://www.dgt.es/nuestros-servicios/permisos-de-conducir/obtener-un-nuevo-permiso-de-conducir/requisitos-preparacion-y-presentacion-a-examen/
- https://www.boe.es/buscar/act.php?id=BOE-A-2009-9481

No se recopilan datos en un servidor. El progreso reside en localStorage del navegador y puede perderse al borrar sus datos. Los tests se pueden repetir. El temporizador del simulacro de texto es de 30 minutos.
