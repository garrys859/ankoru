<p align="center">
  <img src="assets/portada.jpg" alt="Ankoru. Otra vez, esa jugada." width="100%">
</p>

<p align="center">
  <a href="https://github.com/garrys859/ankoru/releases/latest"><img src="https://img.shields.io/github/v/release/garrys859/ankoru?label=versi%C3%B3n&color=a493ff&labelColor=16131f" alt="Última versión"></a>
  <img src="https://img.shields.io/badge/Windows-64%20bits-a493ff?labelColor=16131f" alt="Windows de 64 bits">
  <img src="https://img.shields.io/github/downloads/garrys859/ankoru/total?label=descargas&color=a493ff&labelColor=16131f" alt="Descargas">
</p>

<h3 align="center"><a href="https://github.com/garrys859/ankoru/releases/latest">Descargar Ankoru para Windows</a></h3>

Ankoru graba tus partidas mientras juegas y te ayuda a sacar las mejores jugadas. Se queda en la bandeja, detecta cuándo abres un juego y empieza a grabar solo. Al acabar tienes la partida lista para ver, recortar y compartir.

En League of Legends, además, apunta cada asesinato, muerte, asistencia y objetivo. En vez de buscar esa triple por un vídeo de media hora, haces clic en ella.

El nombre viene de *ankōru* (アンコール), lo que grita el público en Japón para pedir otra.

![La lista de partidas, con filtros por campeón y modo](assets/partidas.jpg)

## Qué hace

**Graba sin que tengas que acordarte.** Abres el juego y graba; lo cierras y para. También puedes pulsar `F8` para guardar solo los últimos segundos.

**Encuentra las jugadas.** Las de LoL salen en una lista al lado del vídeo. Un clic te lleva al momento, y puedes montar un vídeo con todas de una vez.

![El editor, con la lista de jugadas y un tramo a punto de recortar](assets/editor.jpg)

**Separa el sonido.** El juego, tu voz y Discord se graban en pistas distintas. Si tu amigo gritaba demasiado, le bajas el volumen después, sin tocar lo demás. El botón «Equilibrar» lo hace por ti.

![El mezclador, con una pista para cada fuente](assets/mezclador.jpg)

**Pon el orden que quieras.** Filtra por campeón, modo, resultado o fecha, y ordena por duración o por rendimiento. Lo que borras va a una papelera y se puede recuperar.

**Mira cómo vas.** Daño, KDA, oro, visión y aumentos de tus partidas de LoL, por campeón y por modo.

![Estadísticas de las partidas de ARAM: Caos](assets/estadisticas.jpg)

**Haz capturas de pantalla.** `Alt + S` y haces clic en una ventana o arrastras una zona. Puedes añadir flechas, figuras, texto e imágenes, o tapar datos, y moverlo o cambiarlo todo antes de guardarla. Si tienes un menú del clic derecho abierto, sale en la captura.

**Ponlo a tu gusto.** El paisaje del fondo se puede atenuar, desenfocar o quitar desde Ajustes → Apariencia.

**Compártelo.** Los recortes se mandan a tu servidor de Discord con un clic.

<sub>Las capturas de esta página usan partidas y vídeos de ejemplo.</sub>

## Juegos

| Juego | Qué hace Ankoru |
| --- | --- |
| League of Legends | Graba cada partida, marca las jugadas y guarda las estadísticas |
| Teamfight Tactics | Graba y separa cada partida |
| Cualquier otro | Graba la sesión completa y tú sacas los momentos |

¿El tuyo no sale? En **Ajustes → Captura → Añadir juego** eliges uno abierto, uno instalado o el `.exe` que quieras. Iremos añadiendo juegos con jugadas marcadas a medida que sus datos lo permitan.

![Los juegos que se graban y cómo](assets/juegos.jpg)

## Instalar

1. Baja `Ankoru-x.y.z-Setup.exe` desde [la última versión](https://github.com/garrys859/ankoru/releases/latest) y ábrelo.
2. Windows puede avisar de que no conoce el programa, porque el instalador no está firmado. Pulsa **Más información → Ejecutar de todas formas**.
3. Al abrirlo por primera vez eliges el micro, los juegos, la carpeta y la calidad. Se tarda un minuto.

No hace falta instalar nada más. Cuando salga una versión nueva verás un botón **Actualizar** arriba a la derecha: un clic y listo. Tus grabaciones y ajustes se conservan.

**Qué PC necesitas.** Windows de 64 bits; está probado en Windows 11. Ankoru usa la tarjeta gráfica para grabar (NVIDIA, AMD o Intel) y, si no puede, usa el procesador, que cuesta más rendimiento. De momento solo se ha probado a fondo con NVIDIA. A 1080p y con la calidad de fábrica, una hora ocupa unos 5,4 GB.

## Atajos

| Tecla | Acción |
| --- | --- |
| `F8` | Guardar los últimos segundos |
| `Ctrl + F8` | Poner un marcador en la partida |
| `Alt + S` | Capturar una zona de la pantalla |
| `Alt + Impr Pant` | Capturar la ventana |
| `Ctrl + F2` | Capturar el monitor entero |

## Tu privacidad

Los vídeos se quedan en tu PC: no hay cuentas ni servidores de Ankoru. Solo se conecta a internet para buscar actualizaciones en GitHub, traer datos e imágenes de League of Legends y enviar a Discord lo que tú decidas compartir.

**Ten en cuenta que se graba el monitor entero**, no solo la ventana del juego. Si pasas al escritorio en mitad de una partida, eso también queda en el vídeo.

## Preguntas

**¿Dónde está el programa si cierro la ventana?** En la bandeja, junto al reloj. Para cerrarlo del todo: clic derecho en el icono → Salir.

**¿Me pueden banear por usarlo?** Ankoru no toca el juego ni su memoria: graba la pantalla y lee los datos que el propio cliente de LoL ofrece. Aun así, no podemos hablar por cada juego y su antitrampas.

**Algo no va bien.** Cuéntalo en [Issues](https://github.com/garrys859/ankoru/issues): qué juego era, qué tarjeta gráfica tienes y qué pasó.

## Con qué está hecho

Qt 6, [OBS Studio](https://obsproject.com) para grabar y [FFmpeg](https://ffmpeg.org) para el vídeo y el sonido. Cada uno mantiene su licencia; los textos están en `LICENCIAS.txt`, dentro de la carpeta del programa. Este repositorio aloja las descargas.

<sub>Ankoru no está respaldado por Riot Games y no refleja las opiniones de Riot Games ni de nadie que participe oficialmente en la producción o gestión de sus propiedades. Riot Games y todas las propiedades asociadas son marcas comerciales o registradas de Riot Games, Inc.</sub>
