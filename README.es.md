# Cavalera Link

[English](README.md) · [Français](README.fr.md) · **Español**

La aplicación de acompañamiento de **Star Citizen** para tu segunda pantalla. Mientras juegas, muestra en directo tu personaje, tu nave, tus contratos y lo que importa en cada momento. Pensada para la Corsair Xeneon Edge (pantalla táctil de 2560 x 720), también funciona en cualquier otra pantalla, horizontal o vertical.

**Gratis. Windows. En español, inglés y francés.**

**[Descargar el instalador](https://cavalera.news/link?lang=es)** · [Más información en cavalera.news/link](https://cavalera.news/link?lang=es)

## Qué hace

- **A pie**: constantes vitales, equipo y tu personaje en 3D.
- **En vuelo**: tu nave en 3D, escudos, combustible, salto cuántico y su coste antes de saltar.
- **Mandos**: botones que envían órdenes al juego y pantallas multifunción.
- **Preparación**: mapa, contratos, rutas comerciales, fabricación, minería, botín y noticias.
- **En compañía**: amigos, grupos, escuadras y operaciones, con una cuenta de Discord.
- **A tu gusto**: mueve, redimensiona, añade u oculta widgets, crea tus pantallas y tu propio tema.

## De dónde salen los datos

De la telemetría del juego (Alpha 5.0 y posteriores), de su archivo `Game.log` y de datos extraídos de los archivos del juego. Cuando el juego no envía un dato, la aplicación lo dice en lugar de adivinarlo.

La aplicación puede activar la telemetría por ti. Guarda una copia fechada de tu `USER.cfg`.

## Qué sale de tu PC

Tus datos de juego se leen y se procesan en tu PC. La aplicación contacta con otros servicios en estos casos:

| Cuándo | Qué se envía | A quién |
|---|---|---|
| Al iniciar y después cada hora | un identificador de instalación aleatorio, la versión y el canal de actualización, el código de tu tema si tienes uno y tu nombre en el juego | cavalera.news |
| Cuando usas las noticias, la búsqueda, los precios, los mapas o las actualizaciones | la propia consulta, por ejemplo el objeto que buscas | cavalera.news |
| Si vinculas Discord y usas Social | tu situación en el juego: lugar, nave, salud o contrato. Tú eliges quién ve qué en **Compartir** | cavalera.news |
| Cuando las noticias muestran un vídeo o un directo | la solicitud de la imagen de vista previa | YouTube o Twitch |
| Si envías un informe o una pregunta | tu texto, la versión de la aplicación y, en un informe, el registro de la aplicación alrededor de ese momento, además de lo que marques o adjuntes: valores brutos del juego, capturas de pantalla. Puedes leer el contenido exacto antes del envío | cavalera.news. El equipo lo lee en un canal privado de Discord |
| Si dejas activada **Respuesta del asistente de IA** al enviarlo | tu texto, el extracto del registro, un resumen de los datos adjuntos y tus capturas | Anthropic (Claude), que redacta la respuesta |
| Si añades tu propia clave de IA | lo que preguntas al asistente y los datos de la operación que necesita, incluidos los nombres en el juego de sus miembros | el proveedor que hayas elegido (OpenAI, Claude, Gemini o Grok) |

- Mientras no lo cambies, un grupo al que te unes ve tu salud, tu lugar, tu nave y tu contrato. Tus amigos ven que estás en línea, tu sistema estelar y tu nave. Tus organizaciones ven que estás en línea y tu sistema estelar.
- El estado compartido en Social se borra 15 minutos después de tu último envío.
- No se guarda ninguna dirección IP con tu instalación.
- Los nombres de otros jugadores que la aplicación lee en `Game.log` se quedan en tu PC.
- Los informes, las conversaciones y las capturas se borran 30 días después de cerrar el ticket, 180 días después del envío como máximo, o en cuanto pulses **Borrar**. Las copias en Discord se borran también.
- La lectura de pantalla para la minería está desactivada por defecto y se hace en tu PC. No se guarda ni se envía ninguna imagen.

## Sin costes ocultos

La aplicación es gratuita. El asistente de operaciones es opcional y solo funciona con tu propia clave de IA. Las respuestas a tus informes y preguntas no te cuestan nada, y puedes rechazar la IA antes del envío.

## Ayuda y comentarios

Para informar de un problema o hacer una pregunta, usa el botón abajo a la izquierda de la aplicación, o Ctrl + Mayús + F9 en el juego para marcar el instante. Lees la respuesta y sigues la conversación en **Ajustes, Ayuda y debug**. Una IA redacta las respuestas; puedes pedir una persona en cualquier momento.

Si la aplicación no muestra datos en directo, haz clic en el estado de conexión en la parte superior: indica qué falta. Si aparece el botón **Copiar el diagnóstico**, envíanos ese texto con una descripción de lo que has visto.

## Aviso legal

Herramienta de fans no oficial, sin afiliación con Cloud Imperium Games ni aprobación por su parte. Star Citizen®, Roberts Space Industries® y Cloud Imperium® son marcas de Cloud Imperium Rights LLC; las naves, sus modelos, los nombres y el resto del contenido del juego pertenecen a Cloud Imperium Rights LLC y Ltd.
