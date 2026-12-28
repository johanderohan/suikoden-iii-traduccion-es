# Suikoden III — Traducción al español

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/playstation-2/suikoden-iii)**.

Traducción al **español de España** de *Suikoden III* (PlayStation 2, 2002), el RPG de Konami de las
tres historias (Hugo, Chris y Geddoe) con el sistema Trinity Sight, que nunca salió en español.

Se ha traducido **desde la versión americana en inglés** (no desde el japonés), con una biblia de
términos propia para nombres, lugares, runas y objetos.

La traducción se reparte como **parche**: no incluye el juego. Necesitas tu propia copia de la
versión USA para aplicarlo.

## Estado

Última versión: **[v1.0.11 — Armería y batallas de ejército](../../releases/tag/v1.0.11)**.

En la tienda de Dominic, el rótulo «Armería» y los mensajes de compra y venta vuelven a caber en la cabecera. En las batallas de ejército, el jefe de los soldados óseos aparece como «Cap. óseo» para dejar espacio a los PV.

Se ha probado la armería en PCSX2 con Hugo en el capítulo 5. Se comprobaron los dos punteros y el ancho del nombre enemigo en la ISO, sin repetir la guerra contra Yuber. Sigue en investigación un aviso de bloqueo en el pasillo de la Runa Verdadera del Rayo. Esta versión no modifica ese evento.

En la 1.0.10 se ajustaron las seis sinopsis del teatro para que el texto quepa en la ventana de selección. En el guion 5, «Fin de Neclord», y en el 6, «Amor imperial», el nombre del protagonista importado ocupa una línea propia. Los diálogos de las obras se mantienen.

Se han comprobado las seis sinopsis con los textos y glifos de la ISO. Se han visto cinco obras en el castillo. Falta la prueba en una PS2 real.

En la 1.0.9 se hicieron los siguientes cambios.

- Se acortan el diálogo del caballero de Zexen sobre las órdenes del castillo de Brass, una frase del duelo con Edge y el aviso de Kidd cuando falta dinero.
- Se ajustan los avisos de entrenamiento físico y mágico y las cifras de daño y curación de la base en las batallas de ejército.
- Se traducen los cuatro rótulos de fase que seguían en inglés en dos paquetes de batalla.

Se han verificado los textos y gráficos en la ISO. Falta comprobar las escenas concretas del aviso en partida y probar en PS2 real.

En la 1.0.8 se han acortado 23 descripciones de ataques combinados, magia y runas para que quepan en la barra inferior de combate. Entre ellas está la de Tinto, que perdía letras al principio y al final. Los efectos de los ataques se mantienen.

En la 1.0.7, en el menú de comercio, «Historial de precios» pasa a «Historial» para evitar que el texto se salga del recuadro. Se han comprobado las dos copias del rótulo en la ISO. Falta confirmar su aspecto en la aldea de los patos en el capítulo 2.

En la 1.0.6 se ha corregido un diálogo sobre el castillo de Brass que se cortaba antes de terminar. También se ha acortado el anuncio del ganador y se han traducido la ficha de Ultra Gadget Z, seis intervenciones breves y las descripciones de fuego, viento y rayo en las batallas de ejército.

v1.0.5 traduce la carrera de caballos del castillo: menú, marcadores, modos, ayuda con los controles y
avisos. Los rótulos de la carrera van en mayúsculas sin tildes porque esa fuente solo tiene A-Z. Los
créditos finales siguen en inglés a propósito: usan una fuente propia sin ñ ni tildes.

v1.0.4 corrigió dos errores avisados por un jugador y tradujo textos que se habían quedado sin extraer:

- el aviso «No se puede equipar» salía pegado a «Historia de %s Capítulo %d» en el menú de Equipo
  (y lo mismo podía pasar con «Este personaje no puede equipar este objeto» y tres avisos de la
  tarjeta de memoria);
- la lotería estaba en inglés («Lo tiro» / «Me quedo los boletos sin premio», «Te ha tocado el…»);
- también se tradujeron el ascensor del castillo (frases y plantas), la galería y la elección del
  sucesor del Campeón de la Llama.

v1.0.3 corrigió tres errores avisados por un jugador y los parecidos que aparecieron al revisar:

- opciones y avisos que salían pegados al nombre del objeto («AceptoGuion 2» → «Aceptar Guion 2»);
- la condición de victoria «Sobrevivir \_x\_ turnos» de las guerras (el marcador también sale tal
  cual en el original inglés) pasa a «Sobrevivir varios turnos»;
- personajes que hablaban en el género equivocado (Salome, Cecile, Lilly, Sharon, Mua...) y
  tratamientos mal dirigidos: 25 líneas corregidas tras extraer del juego quién dice cada frase de
  8.300 diálogos de escena. No cubre las elecciones del jugador, los PNJ de pueblo ni los minijuegos.

v1.0.2 no cambiaba la traducción respecto a v1.0: solo hizo el parche pequeño (1,6 MB) y rápido.

| Parte | Estado |
|---|---|
| Diálogos de las tres historias, escenas y PNJ | Traducidos (unas 33.500 entradas revisadas) |
| Menús, objetos, runas, habilidades, ayudas, tarjeta de memoria | Traducidos (12.000 cadenas del ejecutable) |
| Nombres de enemigo en combate | Traducidos (sin tildes: esa fuente solo tiene ASCII) |
| Periódico, cartas, teatro, biblioteca, guerra, epílogos | Traducidos; no todos vistos en pantalla |
| Texto dentro de imágenes | 80 rótulos rehechos (menús, Estado, combate, mapa del mundo) |
| Caracteres españoles | **á é í ó ú ü ñ Á É Í Ó Ú Ü Ñ ¡ ¿ « »**, también al escribir el nombre |
| Revisión durante una partida | Parcial (ver abajo) |

Se mantienen a propósito el logotipo, la pantalla de título (START / CONTINUE), los vídeos y algunos
rótulos pequeños de las imágenes.

### Comprobaciones y trabajo pendiente

Se ha jugado en emulador (PCSX2) desde partida nueva y tarjeta de memoria sin formatear:

- arranque, escritura del nombre con letras españolas (Íñigo, Ñúñez), aviso de datos de Suikoden II
  y Trinity Sight;
- la introducción de Hugo completa en Karaya y la de Chris con el Consejo de Vinay del Zexay;
- herrería (mejorar el arma y pagar), guardado formateando la tarjeta, mapa del mundo;
- cinco combates con órdenes, runas y magia, objetos, mensajes, victoria y subida de nivel de Lulu;
- los menús (Objetos, Runas, Habilid., Equipo, Estado con perfil, Formac.) y Ajustes con todos sus
  valores; el combate, la herrería, el guardado y Ajustes se han comparado con las mismas pantallas
  del original en inglés.

Una auditoría automática comprueba en la imagen final los límites de memoria de cada zona, todos los
punteros, las tablas de sectores, las imágenes y la fuente. El parche se ha aplicado sobre el ISO USA
original y el resultado coincide byte a byte con la imagen probada.

**No se ha jugado el juego entero**: no se han visto en pantalla las guerras, los duelos, las tiendas
de compraventa, el castillo, la lotería, la carrera de caballos, el periódico ni los finales. Esos textos están traducidos y medidos
con las fuentes del juego, pero sin comprobar en partida. **No se ha probado en una PS2 real.**
La traducción y su revisión se han hecho con asistencia de IA, sin revisores humanos independientes.

Si encuentras un texto cortado, en inglés o un error, abre una incidencia con una captura.

## Cómo aplicar el parche

1. Descarga el parche `.xdelta` de la sección **[Releases](../../releases)**.
2. Consigue tu copia del juego en versión **USA** (SLUS-20387), como imagen ISO completa.
3. **Comprueba que tu copia es la correcta** antes de nada:

   | | |
   |---|---|
   | Archivo | `Suikoden III (USA).iso` |
   | Tamaño | 4.295.000.064 bytes |
   | MD5 | `904a882671d0c1f1b8cc46c51ef473ff` |
   | SHA-1 | `e6d5afb003904c34fa18306c96e2982d92935490` |

   ```bash
   md5sum "Suikoden III (USA).iso"     # Linux
   md5 "Suikoden III (USA).iso"        # macOS
   CertUtil -hashfile "Suikoden III (USA).iso" MD5   # Windows
   ```

   Si no coincide, el parche fallará o dará un resultado corrupto.
4. Aplica el parche con una de estas herramientas:
   - **Windows**: [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases)
   - **Linux / macOS**: `xdelta3 -d -s "Suikoden III (USA).iso" suikoden-iii-traduccion-es-v1.0.11.xdelta "Suikoden III (ES).iso"`
5. Para **v1.0.11**, comprueba que el ISO resultante tiene MD5 **`ab9e1c84602e27b762823253a038880f`**
   (mismo tamaño que el original). Con v1.0.4 era `ae78e00e8476902683370d0515034546`.
6. Carga el ISO resultante en tu emulador (PCSX2) o en tu método habitual para PS2.

SHA-256 del parche v1.0.11 — `76b35c1457187c865fbbfcd8cbb1b61ca5c018e97599f6da2adea0c41b15021e`

Aplica cada versión sobre el **ISO USA original**, no sobre uno ya traducido.

No se ha probado a continuar con partidas guardadas con la versión inglesa: empieza una partida nueva.

## Aviso

Este proyecto es una traducción hecha por afición, sin ánimo de lucro y sin relación alguna con
Konami. Aquí no se distribuye el juego ni ninguna parte de él: solo un parche que modifica una copia
que ya tengas.

Si eres el titular de los derechos y quieres que retire esto, abre una incidencia y lo hago.
