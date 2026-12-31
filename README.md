# Butaca

Un lanzador de juegos para usar desde el sofá con mando, teclado o ratón.

## Windows x64 · Actualización 13

**Requiere una instalación anterior de Butaca para Windows con su acceso directo original.** Este archivo es un parche, no un instalador independiente. No incluye juegos, archivos de consola, emuladores ni partidas.

Si ya tienes la 10 o una posterior, no hagas nada: Butaca se actualiza sola. Desde una versión anterior hay que instalar la 13 a mano una sola vez, con los pasos de abajo.

### Instalar esta versión

1. Cierra el juego y Butaca. Espera unos segundos.
2. Descarga [Butaca-Windows-x64.exe](https://github.com/marcllort/butaca/releases/latest/download/Butaca-Windows-x64.exe) y comprueba su SHA-256 en la publicación. El ejecutable no tiene firma Authenticode.
3. Ábrelo y confirma la actualización. Para volver a jugar usa el acceso directo Butaca del escritorio. Conserva la carpeta de instalación original.

En modo TV usa izquierda o derecha para elegir una carátula. Pulsa Intro, el botón inferior del mando o haz clic para jugar. Opciones reúne los controles, la imagen, las partidas, el espacio en disco, la guía y las actualizaciones.

Todo se maneja igual con mando, teclado o ratón. Con mando: cruceta o palanca izquierda para moverte, botón inferior para elegir, botón derecho para volver, ☰ para Opciones, botón izquierdo para marcar un favorito y palanca derecha para desplazarte. Escribir nombres o preguntas requiere teclado.

Para importar imágenes opcionales, extrae el paquete local completo y abre el parche junto a la carpeta Arte. El selector funciona también sin imágenes.

### Escritorio y modo TV

Si no detecta un mando, Butaca abre el escritorio la primera vez. Puedes cambiar de vista desde la cabecera. La preferencia, los favoritos y los últimos 24 juegos abiertos desde Butaca se guardan en este PC.

- Pulsa Ctrl + K, escribe un título y pulsa Intro para abrir el primer resultado. También puedes usar las flechas y pulsar Intro.
- Selecciona una carátula con un clic o las flechas y pulsa la estrella para guardarla. Haz doble clic para jugar o usa el botón Jugar.
- Filtra por plataforma, favoritos o recientes. En modo TV basta un clic o el botón inferior del mando para jugar.

### Ventana

Butaca se abre en su propia ventana, con Microsoft Edge o Google Chrome. Si no encuentra ninguno, usa una pestaña de tu navegador.

- **Pantalla completa:** botón ⤢ de la cabecera, F11 u Opciones. Butaca recuerda tu elección.
- **Al jugar:** Butaca se minimiza al abrir un juego y vuelve cuando lo cierras. En Opciones puedes elegir que se quede abierta. Los juegos de Steam, Epic y Riot también la minimizan, pero al terminar tienes que volver tú desde la barra de tareas.
- **Minimizar** y **Cerrar Butaca** están en Opciones, también con el mando. Si vuelves a abrir el acceso directo, aparece la ventana que ya tenías.

### Amigos

**Amigos y chat** abre Steam. También puedes usar el chat web de Steam. Los chats, invitaciones y descargas se gestionan desde el cliente oficial. Riot y Epic tienen accesos a sus clientes, sin sincronización de contactos.

La lista integrada es opcional. Si ya utilizas una clave personal de [Steam Web API](https://steamcommunity.com/dev), puedes iniciar Butaca con la variable local BUTACA_STEAM_WEB_KEY configurada para ese proceso. No compartas la clave ni la pegues en el asistente. Si no tienes una, usa Amigos y chat.

Con la clave configurada y una sesión activa de Steam, Butaca consulta directamente a Valve al abrir el escritorio y aproximadamente cada minuto mientras está visible. Solo muestra amigos con estado visible. La privacidad del perfil puede limitar los resultados. La lista se mantiene en memoria, fuera del canal de actualizaciones.

### Juegos de PC

Cada vez que abres Butaca, busca juegos instalados de Steam y Epic Games, VALORANT y League of Legends. Los muestra en la misma fila que los demás juegos. Las imágenes de Steam se leen de la caché local cuando están disponibles. La detección no envía tu biblioteca al canal de actualizaciones.

Los juegos de PC se abren con Steam, Epic Games Launcher o Riot Client. Es posible que debas iniciar sesión o actualizar el juego. Cada título conserva sus propios controles y ajustes. Puedes usar el mando para elegirlo aunque necesites teclado y ratón para jugar.

### Juegos locales

Para registrar varios títulos compatibles de una vez, coloca el parche junto a una carpeta Juegos. Dentro, usa un archivo .nup por título o una carpeta por juego que contenga exefs/main y romfs. Vuelve a abrir el parche. Los juegos se registran en su ubicación actual. No los muevas después. Usa únicamente contenido que tengas derecho a utilizar.

### Ajustes y partidas

La precarga de shaders es opcional. Puede alargar el primer arranque y reducir algunas pausas durante la partida. Si falta memoria, inicia sin precargar.

**Partidas guardadas** permite tener varias partidas por juego en Lichii y en MKW Recomp: guardar copias con nombre, cambiar entre ellas, empezar otra desde cero e importar un ZIP de confianza. Al cambiar, Butaca guarda antes tu progreso. También hace una copia automática al abrir un juego si la partida ha cambiado, y conserva las ocho últimas. Las partidas de Steam, Epic y Riot las gestiona cada plataforma.

### Liberar espacio

**Espacio en disco** muestra lo que ocupa cada juego y permite desinstalarlo. Siempre pregunta antes y conserva las partidas. Los juegos de Steam, Epic y Riot se desinstalan desde su plataforma.

### Series y pelis

Accesos a servicios oficiales, como RTVE Play, 3Cat, Pluto TV o Netflix, en tu navegador y con tu cuenta. **Enviar a la tele** abre la duplicación de pantalla de Windows, compatible con muchos Fire TV. El PC necesita Wi-Fi. Algunos servicios bloquean la imagen al duplicar. En ese caso usa su aplicación en la tele.

### Asistente opcional

En Asistente puedes probar el mando, guardar una copia de la partida de Ocarina o revisar la resolución interna de Lichii sin conectarte a Google. Cierra el emulador para cambiar el perfil. Butaca guarda una copia del perfil anterior, comprueba el cambio y permite deshacer el ajuste. Los cambios de resolución solo afectan a Lichii.

Para preguntas libres, pulsa Conectar Google y sigue los pasos. Puedes pedir «Me da tirones al entrar en una zona nueva, ¿qué puedo probar?» y continuar con «¿Cómo compruebo si ha mejorado?». Las sugerencias de acciones locales requieren un clic. Detener una consulta no revierte cambios ya realizados.

Conectar con Google descarga Antigravity CLI para Windows desde Google y comprueba su SHA-512. Requiere una cuenta compatible y utiliza su cuota. Se envían a Google la consulta, el título y plataforma seleccionados, contexto reciente y estado básico de rendimiento, memoria y detección de mando. La sesión pertenece a Antigravity. Vaciar el chat solo limpia la vista local.

El modo consulta usa la planificación de Antigravity. Si activas el modo sin confirmaciones, el agente podrá ejecutar comandos, acceder a la red y cambiar o eliminar archivos con tus permisos de Windows. La carpeta de trabajo no constituye un límite de seguridad. Desactívalo desde el asistente. No compartas contraseñas ni pegues instrucciones de terceros.

### Actualizaciones

Desde la versión 10, Butaca se actualiza sola. Al abrirla, y cada pocas horas mientras sigue abierta, consulta el [canal firmado](https://butaca-actualizaciones.mac12llm.workers.dev/stable.json), descarga la versión nueva y la deja preparada. Se usa la próxima vez que abras Butaca, o al momento con «Reiniciar y actualizar». Nunca cambia nada con un juego abierto en Lichii. Opciones → Buscar actualizaciones lo comprueba en ese instante.

Antes de instalar, el lanzador verifica la firma Ed25519 del canal y el SHA-256 de cada archivo. Los lanzadores se descargan desde este repositorio y las versiones compatibles de Lichii desde su proyecto oficial. La versión anterior, los juegos y las partidas se conservan.

Linux y macOS aún no tienen una descarga en este repositorio.
