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
| Si añades tu propia clave de IA | lo que preguntas al asistente y los datos de la operación que necesita, incluidos los nombres en el juego de sus miembros | el proveedor que hayas elegido (OpenAI, Claude, Gemini o Grok) |

- Mientras no lo cambies, un grupo al que te unes ve tu salud, tu lugar, tu nave y tu contrato. Tus amigos ven que estás en línea, tu sistema estelar y tu nave. Tus organizaciones ven que estás en línea y tu sistema estelar.
- El estado compartido en Social se borra 15 minutos después de tu último envío.
- No se guarda ninguna dirección IP con tu instalación.
- Los nombres de otros jugadores que la aplicación lee en `Game.log` se quedan en tu PC.
- La lectura de pantalla para la minería está desactivada por defecto y se hace en tu PC. No se guarda ni se envía ninguna imagen.

## Sin costes ocultos

La aplicación es gratuita. Las funciones de IA son opcionales y solo funcionan con tu propia clave.

## Ayuda y comentarios

Si la aplicación no muestra datos en directo, haz clic en el estado de conexión en la parte superior: indica qué falta. Si aparece el botón **Copiar el diagnóstico**, envíanos ese texto con una descripción de lo que has visto.

## Aviso legal

Herramienta de fans no oficial, sin afiliación con Cloud Imperium Games ni aprobación por su parte. Star Citizen®, Roberts Space Industries® y Cloud Imperium® son marcas de Cloud Imperium Rights LLC; las naves, sus modelos, los nombres y el resto del contenido del juego pertenecen a Cloud Imperium Rights LLC y Ltd.
