# Butaca

Un lanzador de juegos para usar desde el sofá con mando, teclado o ratón.

## Windows x64 · Actualización 5

**Requiere una instalación anterior de Butaca para Windows con su acceso directo original.** Este archivo es un parche, no un instalador independiente. No incluye juegos, archivos de consola, emuladores ni partidas.

**Desde Butaca 2, 3 o 4** cierra el juego, abre Opciones → Actualizar Butaca y confirma. Cuando termine, cierra la ventana y abre Butaca desde el escritorio.

### Actualización manual

1. Cierra el juego y la pestaña de Butaca. Espera unos segundos.
2. Descarga [Butaca-Windows-x64.exe](https://github.com/marcllort/butaca/releases/latest/download/Butaca-Windows-x64.exe) y comprueba su SHA-256 en la publicación. El ejecutable no tiene firma Authenticode.
3. Ábrelo y confirma la actualización. Para volver a jugar usa el acceso directo Butaca del escritorio. Conserva la carpeta de instalación original.

En modo TV usa izquierda o derecha para elegir una carátula. Pulsa Intro, el botón inferior del mando o haz clic para jugar. Opciones reúne los controles, la imagen, las partidas, la guía y las actualizaciones.

Para importar imágenes opcionales, extrae el paquete local completo y abre el parche junto a la carpeta Arte. El selector funciona también sin imágenes.

### Escritorio y modo TV

Si no detecta un mando, Butaca abre el escritorio la primera vez. Puedes cambiar de vista desde la cabecera. La preferencia, los favoritos y los últimos 24 juegos abiertos desde Butaca se guardan en este PC.

- Pulsa Ctrl + K, escribe un título y pulsa Intro para abrir el primer resultado. También puedes usar las flechas y pulsar Intro.
- Selecciona una carátula con un clic o las flechas y pulsa la estrella para guardarla. Haz doble clic para jugar o usa el botón Jugar.
- Filtra por plataforma, favoritos o recientes. En modo TV basta un clic o el botón inferior del mando para jugar.

### Amigos

**Amigos y chat** abre Steam. También puedes usar el chat web de Steam. Los chats, invitaciones y descargas se gestionan desde el cliente oficial. Riot y Epic tienen accesos a sus clientes, sin sincronización de contactos.

La lista integrada es opcional. Si ya utilizas una clave personal de [Steam Web API](https://steamcommunity.com/dev), puedes iniciar Butaca con la variable local BUTACA_STEAM_WEB_KEY configurada para ese proceso. No compartas la clave ni la pegues en el asistente. Si no tienes una, usa Amigos y chat.

Con la clave configurada y una sesión activa de Steam, Butaca consulta directamente a Valve al abrir el escritorio y aproximadamente cada minuto mientras está visible. Solo muestra amigos con estado visible. La privacidad del perfil puede limitar los resultados. La lista se mantiene en memoria, fuera del canal de actualizaciones.

### Juegos de PC

Cada vez que abres Butaca, busca juegos instalados de Steam y Epic Games, VALORANT y League of Legends. Los muestra en la misma fila que los demás juegos. Si acabas de instalar uno, cierra y vuelve a abrir Butaca. Las imágenes de Steam se leen de la caché local cuando están disponibles. La detección no envía tu biblioteca al canal de actualizaciones.

Los juegos de PC se abren con Steam, Epic Games Launcher o Riot Client. Es posible que debas iniciar sesión o actualizar el juego. Cada título conserva sus propios controles y ajustes. Puedes usar el mando para elegirlo aunque necesites teclado y ratón para jugar.

### Juegos locales

Para registrar varios títulos compatibles de una vez, coloca el parche junto a una carpeta Juegos. Dentro, usa un archivo .nup por título o una carpeta por juego que contenga exefs/main y romfs. Vuelve a abrir el parche. Los juegos se registran en su ubicación actual. No los muevas después. Usa únicamente contenido que tengas derecho a utilizar.

### Ajustes y partidas

La precarga de shaders es opcional. Puede alargar el primer arranque y reducir algunas pausas durante la partida. Si falta memoria, inicia sin precargar. Opciones → Partidas de Ocarina permite guardar una copia e importar un ZIP de confianza con la misma estructura que la partida existente. Cierra el juego antes. La coincidencia de nombres no garantiza la compatibilidad del contenido.

### Asistente opcional

En Asistente puedes probar el mando, guardar una copia de la partida de Ocarina o revisar la resolución interna de Lichii sin conectarte a Google. Cierra el emulador para cambiar el perfil. Butaca guarda una copia del perfil anterior, comprueba el cambio y permite deshacer el ajuste. Los cambios de resolución solo afectan a Lichii.

Para preguntas libres, pulsa Conectar Google y sigue los pasos. Puedes pedir «Me da tirones al entrar en una zona nueva, ¿qué puedo probar?» y continuar con «¿Cómo compruebo si ha mejorado?». Las sugerencias de acciones locales requieren un clic. Detener una consulta no revierte cambios ya realizados.

Conectar con Google descarga Antigravity CLI para Windows desde Google y comprueba su SHA-512. Requiere una cuenta compatible y utiliza su cuota. Se envían a Google la consulta, el título y plataforma seleccionados, contexto reciente y estado básico de rendimiento, memoria y detección de mando. La sesión pertenece a Antigravity. Vaciar el chat solo limpia la vista local.

El modo consulta usa la planificación de Antigravity. Si activas el modo sin confirmaciones, el agente podrá ejecutar comandos, acceder a la red y cambiar o eliminar archivos con tus permisos de Windows. La carpeta de trabajo no constituye un límite de seguridad. Desactívalo desde el asistente. No compartas contraseñas ni pegues instrucciones de terceros.

### Actualizaciones

Opciones → Actualizar Butaca consulta el [canal firmado](https://butaca-canal.mac12llm.workers.dev/stable.json). Cada actualización requiere confirmación. El lanzador verifica la firma Ed25519 del catálogo y los SHA-256 de las versiones publicadas. El canal solo distribuye metadatos. Los lanzadores se descargan desde este repositorio y las versiones compatibles de Lichii desde su proyecto oficial. La instalación anterior se conserva.

Linux y macOS aún no tienen una descarga en este repositorio.
