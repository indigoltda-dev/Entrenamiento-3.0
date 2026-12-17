# MI ENTRENAMIENTO 2.1 — candidata a revisión

Aplicación PWA estática, sin dependencias externas, cuentas, publicidad ni API. La propuesta deportiva A/B/C está **desactivada** hasta pulsar «Aprobar y activar programa» y confirmar. No contiene el respaldo privado del usuario. No es un producto médicamente validado.

## Programa revisado 2.1
Tres sesiones de siete ejercicios, 17/18/17 series de trabajo planificadas antes de omisiones. Objetivo de duración: 75 minutos, incluido calentamiento, sin cardio; no es una garantía de tiempo. Prioridad: proporción, pecho, amplitud de espalda y hombros, piernas y glúteos. El RIR de los compuestos es conservador (3), descansos de 3–4 min, aislamientos de 90–120 s; se pueden modificar. Los presses de pecho comienzan omitidos por precaución, y se retoman únicamente si no provocan dolor. Consulta a un profesional sanitario si el dolor persiste o limita el movimiento. No hay obligación de completar todos los ejercicios. Si la barra de sentadilla molesta el hombro, usa la sustitución Prensa 45. Las variantes con agarre neutro tienen identificadores propios y no heredan las cargas de variantes anteriores.

Si ya usas la versión 2.0 en la misma URL, exporta primero un respaldo, actualiza los archivos y abre Programa → Cargar propuesta revisada A/B/C. Esta opción reemplaza únicamente las plantillas tras confirmación y conserva historial y sesión pendiente; exige que no haya una sesión activa. No sobrescribe automáticamente programas personalizados. Luego revisa y aprueba. El programa de una instalación nueva ya es la propuesta revisada, pendiente de aprobación.

## Publicación gratuita (GitHub Pages)
1. Descomprime el ZIP. Crea un repositorio público vacío en https://github.com/new (por ejemplo `mi-entrenamiento-v2`). Usa el plan gratuito. No subas tu JSON privado.
2. En el repositorio, usa Add file → Upload files. Sube el **contenido** de la carpeta extraída del ZIP al nivel raíz (index.html, model.js, app.js, style.css, manifest.json, sw.js, los tres iconos y `.nojekyll` si es posible). Los archivos LEEME y tests son opcionales. No subas el ZIP como único archivo.
3. Confirma los cambios en la rama `main`. Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save.
4. Abre el enlace HTTPS que GitHub Pages publica. Debe verse la pantalla de inicio. Mantén la página abierta en la primera carga para que el service worker precargue archivos.
5. Si luego actualizas la aplicación, conserva la misma URL y aumenta la versión de caché en sw.js; realiza un respaldo antes de actualizar. No publiques el JSON del historial, ni capturas con datos personales.

Documentación: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Instalación
- Android: abre la URL HTTPS en Chrome, menú ⋮ → Instalar aplicación o Añadir a pantalla de inicio. Si el navegador presenta su propio diálogo, confirma.
- iPhone: abre la URL en Safari → Compartir → Añadir a pantalla de inicio → Añadir. En las versiones que ofrezcan «Abrir como app web», actívalo. Importa el respaldo desde la app instalada, no desde otra ventana si el almacenamiento no se comparte.
- Escritorio: Chrome/Edge, icono de instalación en la barra de direcciones o menú, si se ofrece. También funciona como web normal.
- Prueba offline: abre todas las vistas con conexión, cierra y vuelve a abrir en modo avión. Si no carga, vuelve a conectarte y verifica el service worker. El ZIP no es un APK y abrir index.html directamente no permite garantizar instalación u offline.

## Migración del respaldo
1. Conserva el archivo original intacto. En la versión antigua, exporta un respaldo actualizado si has entrenado desde el 9 de diciembre de 2026.
2. Instala/abre 2.1 en el dispositivo donde la utilizarás. Ajustes → Importar archivo original o v2. Selecciona el JSON original desde Archivos/Descargas/Drive, confirma y revisa Progreso → Historial de fuerza.
3. Para el respaldo proporcionado deben aparecer 13 sesiones, entre 28/10 y 09/12/2026, y 304 series marcadas como completadas (320 registros de series). El JSON original se conserva dentro de `archives`; sus sesiones se copian sin modificar sus campos. La nueva versión no se apropia automáticamente de la base IndexedDB antigua. El formato original carece de RIR y datos de recuperación.
4. Exporta el nuevo JSON desde Ajustes. Guarda una copia fuera del navegador después de cada sesión importante. Reimportar el mismo JSON original no debe duplicar las sesiones. Una importación v2 sobre datos existentes combina historial y mediciones, conserva el plan y la sesión activa locales; para trasladar el plan y sesión activa v2, importa en una instalación nueva vacía. Si el respaldo original contiene sesión activa, se conserva en el archivo original archivado, pero no se transforma automáticamente a sesión activa v2.
5. El almacenamiento IndexedDB es local por origen/dispositivo. No hay sincronización automática ni garantía contra borrado del navegador. No borres la app antigua hasta verificar la nueva.

## Uso
- Entrenar: el programa rota A, B, C solo al finalizar una sesión con al menos una serie de trabajo completada. No hay vencimiento por fecha. Las plantillas se editan desde Programa. Durante el entrenamiento, ⋯ permite sustituir, reordenar o eliminar. Los cambios son temporales salvo que pulses «Guardar plantilla para próximas sesiones».
- Una sustitución presenta movimientos del mismo patrón y grupo muscular; las cargas quedan vacías deliberadamente. Se muestra historial comparable por ejercicio y unidad exacta. Para preservar series ya realizadas, la sustitución agrega un ejercicio nuevo. Los ejercicios sin alternativa de idéntico patrón pueden omitirse y reemplazarse manualmente desde biblioteca.
- Marca ✓ para registrar cada serie. RIR opcional; para progresión automática orientativa se exige RIR registrado. Descanso por defecto según esfuerzo, +30 segundos (configurable) si RIR bajo, fatiga alta o caída de repeticiones. Puedes pausar, aumentar y cerrar. No reduce cargas automáticamente. Los avisos dependen de permisos y comportamiento del navegador; con pantalla bloqueada no se garantizan.
- Calentamiento: registra duración y movilidad; introduce primero la carga de trabajo y pulsa + Aproximación para generar 40/60/80% con 10/6/3 repeticiones. Redondeo a 0,1 unidades: ajústalo a las cargas disponibles. No se calcula para asistencia o selectores ambiguos. No cuenta como serie efectiva.
- Cardio: 30/45/60 minutos o personalizada, configura tramos antes de iniciar, velocidad e inclinación en trotadora. La distancia es estimada con la velocidad programada; bicicleta requiere introducir distancia de la máquina si la quieres registrar. Permite contexto independiente/posterior a fuerza, FC y RPE. Sin sensores ni control de la máquina. Pausa y reanuda manualmente.
- Progreso: estadísticas separadas por unidad exacta y ejercicio, series semanales por músculo principal (sin estimar contribución secundaria), peso, cintura, brazo, sueño, fatiga y molestias. Los registros históricos dudosos se señalan con ⚠, y se excluyen de estadísticas comparables. No se corrigen automáticamente; los ejercicios ambiguos pueden no aparecer en gráficos. No es medición directa de hipertrofia.

## Código y pruebas
- `model.js`: catálogo, propuesta, migración, validaciones, comparabilidad y reglas.
- `app.js`: navegación, formularios, IndexedDB, entrenamiento, cardio, gráficos y temporizador.
- `style.css`: temas, adaptación de pantalla y componentes táctiles.
- `manifest.json`, `sw.js`, iconos: instalación y caché offline.
- `tests/model.test.js`: ejecutar con `node tests/model.test.js /ruta/al/respaldo.json` (Node 18+). No requiere instalar dependencias.
- `tests/browser.py`: prueba de interfaz, requiere Python, Playwright y Chromium, con servidor local en puerto 8765. Ajusta ruta del ejecutable si hace falta. Ejecutar `python -m http.server 8765` desde la raíz y, en otra terminal, `python tests/browser.py /ruta/al/respaldo.json`. **El navegador de este entorno bloqueó localhost por política; no se completó esta prueba.**

## Limitaciones
Candidata funcional de código, no versión certificada para uso exclusivo. Falta validar en Android/iOS físicos, la instalación PWA real, accesibilidad y avisos con pantalla bloqueada. El navegador de pruebas del entorno no permitió abrir localhost. No se dispone de antecedentes médicos detallados verificables, ni de identificación segura de todos los equipos/unidades históricos. Las correcciones del historial original deben confirmarse antes de implementarse. No hay edición de sesiones históricas en esta versión; se preservan para evitar cambios accidentales. No se ha publicado en GitHub ni se han creado cuentas. El plan se activa mediante aprobación expresa en la aplicación.

Referencia deportiva: ACSM 2026, DOI 10.1249/MSS.0000000000003897. Referencias de producto: https://www.hevyapp.com/features/workout-rest-timer/ ; https://www.strong.app/ ; https://help.fitbod.me/hc/en-us/articles/43489509474455-How-does-Fitbod-choose-which-exercises-to-give-me .
