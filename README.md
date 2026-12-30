# Butaca

Un lanzador de juegos para usar desde el sofá con mando, teclado o ratón.

## Windows x64 · Actualización 4

**Requiere una instalación anterior de Butaca para Windows con su acceso directo original.** Este archivo es un parche, no un instalador independiente. No incluye juegos, archivos de consola, emuladores ni partidas.

**Desde Butaca 2 o 3** cierra el juego, abre Opciones → Actualizar Butaca y confirma. Cuando termine, cierra la ventana y abre Butaca desde el escritorio.

### Actualización manual

1. Cierra el juego y la pestaña de Butaca. Espera unos segundos.
2. Descarga [Butaca-Windows-x64.exe](https://github.com/marcllort/butaca/releases/latest/download/Butaca-Windows-x64.exe) y comprueba su SHA-256 en la publicación. El ejecutable no tiene firma Authenticode.
3. Ábrelo y confirma la actualización. Para volver a jugar usa el acceso directo Butaca del escritorio. Conserva la carpeta de instalación original.

Usa izquierda o derecha para elegir una carátula. Pulsa Intro, el botón inferior del mando o haz clic para jugar. Opciones reúne los controles, la imagen, las partidas, la guía y las actualizaciones.

Para importar imágenes opcionales, extrae el paquete local completo y abre el parche junto a la carpeta Arte. El selector funciona también sin imágenes.

### Juegos de PC

Cada vez que abres Butaca, busca juegos instalados de Steam, VALORANT y League of Legends. Los muestra en la misma fila que los demás juegos. Si acabas de instalar uno, cierra y vuelve a abrir Butaca. Las imágenes de Steam se leen de la caché local cuando están disponibles. La detección no envía tu biblioteca al canal de actualizaciones.

Los juegos de PC se abren con Steam o Riot Client. Es posible que debas iniciar sesión o actualizar el juego. Cada título conserva sus propios controles y ajustes. Puedes usar el mando para elegirlo aunque necesites teclado y ratón para jugar.

### Juegos locales

Para registrar varios títulos compatibles de una vez, coloca el parche junto a una carpeta Juegos. Dentro, usa un archivo .nup por título o una carpeta por juego que contenga exefs/main y romfs. Vuelve a abrir el parche. Los juegos se registran en su ubicación actual. No los muevas después. Usa únicamente contenido que tengas derecho a utilizar.

### Ajustes y partidas

La precarga de shaders es opcional. Puede alargar el primer arranque y reducir algunas pausas durante la partida. Si falta memoria, inicia sin precargar. Opciones → Partidas de Ocarina permite guardar una copia e importar un ZIP de confianza con la misma estructura que la partida existente. Cierra el juego antes. La coincidencia de nombres no garantiza la compatibilidad del contenido.

### Asistente opcional

Conectar con Google descarga Antigravity CLI para Windows desde Google y comprueba su SHA-512. Requiere una cuenta compatible y utiliza su cuota. Se envían a Google la consulta, contexto reciente y estado básico de rendimiento, memoria y detección de mando. La sesión pertenece a Antigravity. Vaciar el chat solo limpia la vista local.

El modo consulta usa la planificación de Antigravity. Si activas el modo sin confirmaciones, el agente podrá ejecutar comandos, acceder a la red y cambiar o eliminar archivos con tus permisos de Windows. La carpeta de trabajo no constituye un límite de seguridad. Desactívalo desde el asistente. No compartas contraseñas ni pegues instrucciones de terceros.

### Actualizaciones

Opciones → Actualizar Butaca consulta el [canal firmado](https://butaca-canal.mac12llm.workers.dev/stable.json). Cada actualización requiere confirmación. El lanzador verifica la firma Ed25519 del catálogo y los SHA-256 de las versiones publicadas. El canal solo distribuye metadatos. Los lanzadores se descargan desde este repositorio y las versiones compatibles de Lichii desde su proyecto oficial. La instalación anterior se conserva.

Linux y macOS aún no tienen una descarga en este repositorio.
