# Sailmaniac

**Vela latina de 21 palmos · CN Santa Lucía**

Una regata retro de 8 bits en el Mar Menor: diez barcos de la flota de Santa Lucía, ocho boyas en orden, viento que rola despacio como el de verdad y la obligación de navegar bien para ganar. De popa vuelas; de proa al viento te paras.

**[▶ Jugar en el navegador](https://kr0n7.github.io/sail/)**

Sin instalar nada, en escritorio y en móvil. El juego detecta si entras desde un teléfono o una tableta táctil y presenta la versión optimizada: campo a pantalla completa, instrumentos compactos y timón táctil.

## Versión 1.0

**Sailmaniac v1.0** (diciembre de 2026) es la primera versión completa del juego. La versión se ve en la esquina de la pantalla de inicio y al final de las instrucciones.

La 1.0 incluye:

- **Física de vela de verdad**: velocidad por ángulo al viento, viradas que cuestan arrancada, zona muerta de proa al viento y quedarse aproado como problema real. El viento rola despacio, entra a rachas, lleva sus nombres mediterráneos y se anuncia con previsión de rolada.
- **La flota de Santa Lucía**: los diez barcos de vela latina de 21 palmos, cada uno con su casco, su vela, sus estadísticas de serie y su carácter; los rivales navegan con la misma física y distinta pericia. Para el jugador se desbloquean ganando cosas, desde los tres más humildes, con un onceavo barco secreto, el único que con el taller a tope llega a estadísticas perfectas.
- **Modos completos**: 1 jugador, 2 jugadores en pantalla compartida con timones propios en móvil, y campeonato de 10 regatas con podio que se guarda solo para continuar donde lo dejaste.
- **Taller RPG por barco**: puntos y mejoras pertenecen al barco, no al patrón, y se conservan entre modos. Vela, quilla, timón y casco en niveles 0 a 3, con estadísticas base bajas (VEL, CEN, MAN y CAS) que solo crecen en el taller.
- **Mapas con semilla**: boyas y entre 3 y 5 rocas al azar en cada regata; misma semilla, mismo mapa y misma parrilla, para la revancha. La revancha entra desde un enlace `?semilla=NNNNNN`, y el resultado se comparte con puesto, tiempo, clasificación completa y enlace directo.
- **Integridad de casco y hundimientos**: cada barco tiene su estadística CAS de serie (75, 100 o 125 de integridad) y los choques dañan el casco en vez de restar tiempo, según la velocidad del golpe. A 0, el barco se hunde con su vela caída, sonido de agua 8-bit y pecio a la deriva del viento que sigue siendo un obstáculo, para toda la flota.
- **Presentación 8-bit**: pixel art dibujado por código a resolución real de la pantalla, chiptune marinera generada con WebAudio, versión móvil a pantalla completa con instrumentos compactos e icono para instalarlo como aplicación web.

## Qué es

Sailmaniac es un juego de regatas con física de vela de verdad, no un arcade de esquivar cosas. La velocidad depende del ángulo respecto al viento, las viradas cuestan arrancada, sin velocidad el timón no manda y quedarse aproado es un problema real que hay que resolver dejando caer la proa. El viento cambia de dirección y fuerza con la lentitud del viento real, se nombra como se nombra aquí y se anuncia con previsión de rolada para que puedas anticiparte.

Encima de eso hay un juego completo: modos para uno y dos jugadores, campeonato de diez regatas con podio, taller de mejoras que progresa barco a barco, mapas aleatorios con semilla y un hall de la fama con récords guardados.

## Cómo se juega

Guía tu barco por las **8 boyas en orden** contra el resto de la flota. La boya que toca parpadea y una flecha marca el rumbo hacia ella. Cada boya suma **+6 segundos** al reloj. Los choques ya no restan tiempo: dañan la **integridad de casco**, que manda la estadística **CAS** de serie de cada barco: CAS 1 son 75, CAS 2 son 100 y CAS 3 son 125. Una roca quita hasta **26** y te empuja; abordar a otro barco, hasta **8** a cada implicado, con empujón suave y pérdida de arrancada. El daño va según el golpe: rozarse en una montonera navegando en la misma dirección daña poco, estrellarse de frente o contra una roca a velocidad, mucho. Los rivales llevan cuidado sin navegar en conserva: pelean la posición de cerca y se forman montoneras, así que hundirse es un riesgo real, pero en una regata normal acaba a flote la mayoría de la flota. La integridad se ve sobre tu barco y en el panel; los rivales muestran barra cuando están dañados.

A **0 de casco**, el barco se hunde: vela caída, sonido de agua 8-bit y pecio a la deriva del viento, que sigue siendo un obstáculo y se mueve cuando lo chocas. Vale para toda la flota. Si te hundes tú, se ve el hundimiento un momento y la regata termina en el puesto que lleves por boyas y progreso; a igual progreso, un barco a flote va delante de uno hundido. En 2 jugadores, si se hunde uno el otro sigue navegando; si se hunden los dos, termina la regata.

### Navegar

- De **popa** (viento por detrás) y en **largos** se vuela. De **ceñida**, contra el viento en bordos en zigzag, se avanza más despacio pero se gana barlovento.
- De **proa al viento** está la zona muerta: el barco se para. Si quedas **aproado**, el timón no responde hasta recuperar arrancada; deja caer la proa a sotavento, coge viento y vuelve a ceñir.
- Entra en cada **virada** con velocidad y no apures el ángulo: ceñir demasiado frena más que abrir un poco.
- El viento **rola despacio** y entra a rachas. La previsión del panel de instrumentos anuncia la rolada de los próximos 20 segundos: virar con el role a favor es media regata.
- Ojo con la **escora**: pasado de trapo en las rachas, el barco se tumba y frena.

### La rosa de los vientos

En la esquina del campo, la flecha amarilla y las olas marcan hacia dónde sopla el viento; el círculo y el nombre resaltado, de dónde viene. Los ocho vientos llevan su nombre mediterráneo: **Tramontana, Gregal, Levante, Jaloque, Mediodía, Lebeche, Poniente y Mistral**. La marca blanca es tu rumbo. El panel superior repite viento, nudos, previsión y tu punto de navegación.

## Modos de juego

| Modo | Qué es |
|---|---|
| **1 jugador** | Una regata contra los otros nueve barcos de la flota. |
| **2 jugadores** | Pantalla compartida y mismo viento, con ocho rivales. Cada uno elige barco, incluso el mismo. |
| **Campeonato** | 10 regatas con mapa nuevo en cada una, puntos acumulados, taller entre regatas y entrega de premios con podio para los tres primeros. Se guarda solo: si cierras a mitad, al volver puedes continuar donde lo dejaste. El ganador se lleva el Trofeo Carabela de Plata. |
| **Taller** | Mejora tus barcos con los puntos ganados en regata. |
| **Hall de la fama** | Mejores tiempos, victorias, podios, mejor puesto, puntos, barcos desbloqueados, leyendas y Carabelas por barco con sus estrellas. |

Según el puesto se suman **25-18-15-12-10-8-6-4-2-1** puntos. En campeonato se acumulan regata a regata, con desempate por victorias, podios y último puesto. Tus récords se guardan en el navegador y se consultan en el **hall de la fama**, desde la selección de modo.

### Trofeo Carabela de Plata

El barco ganador del campeonato se lleva el **Trofeo Carabela de Plata**, el título principal de regularidad de la vela latina de 21 palmos del CN Santa Lucía: **vela dorada permanente** —con su patrón y su acento propios encima, para seguir reconociéndolo—, **una estrella ★ por cada campeonato ganado**, visible junto a su nombre en regata, en la selección y en el taller, y **+1 nivel de taller gratis**. Trofeos y estrellas se acumulan y se guardan por barco en el navegador.

Si ganas tú, eliges la mejora gratuita en la pantalla de podio; si sales sin elegir, queda pendiente y se canjea gratis en el taller de ese barco. Si gana un rival, su barco recibe la vela dorada, la estrella y la mejora automática en su punto más flojo, y navega con ella en las siguientes regatas.

## Hall de la fama

Desde la selección de modo, **★ Hall de la fama** abre tus récords: mejores tiempos con su barco, victorias, podios, mejor puesto, regatas, Carabelas ganadas y mejor resultado en el campeonato, récord de puntos, puntos de taller de la flota, barcos desbloqueados y la lista completa de la flota con estrellas ★, trofeos, nivel y puntos por barco. El barco secreto sigue saliendo como **?** con candado hasta desbloquearlo.

Todo tu progreso se guarda en este navegador: mejoras, puntos, barcos desbloqueados, trofeos, récords y la Carabela en curso. Si borras los datos del navegador o juegas en otro navegador o dispositivo, empiezas de cero. Los barcos completos muestran su progreso hacia **◆ leyenda** y, al conseguirla, su marca en la lista.

## Taller RPG: tu barco progresa

Los puntos y las mejoras pertenecen **al barco, no al patrón**. Cada barco tiene su saldo y sus niveles, guardados en el navegador, y se mantienen igual en 1 jugador, 2 jugadores y campeonato: cambiar de modo o de barco no pierde nada. En 2 jugadores podéis elegir el mismo barco; ambos navegáis con sus mejoras y ambos sumáis puntos a ese barco.

Cada barco nace con estadísticas de serie **VEL** (velocidad), **CEN** (ceñida), **MAN** (maniobra) y **CAS** (casco) bajas y distintas, entre 1 y 3, fijas entre sesiones. CAS manda en la integridad de serie: 75, 100 o 125. Ningún barco viene con todo al máximo: el crecimiento viene del taller, hasta un máximo de 6 por estadística. En la selección se ve la base en amarillo y la mejora en verde, junto al nivel y los puntos de cada barco.

Cada regata da puntos de taller según el puesto (12-10-8-7-6-5-4-3-2-1, distintos de los puntos del campeonato): ganar da para una mejora inicial y sobran 2, y hasta el último puesto suma algo. Las mejoras, en niveles 0 a 3 con coste de 10, 20 y 30 puntos. Completar un barco cuesta 240 puntos en total: unas 20 regatas ganando siempre, o unas 40 quedando quinto, así que es progresión de varios campeonatos, no de una tarde.

- **Vela**: más velocidad en largos y popa. Se ve más grande.
- **Quilla**: mejor ceñida y menos abatimiento.
- **Timón**: gira antes y sale mejor del aproado.
- **Casco**: sube CAS, +25 de integridad máxima y 10 % menos daño por nivel (un CAS 2 pasa de 100 a 175; en nivel 3, un golpe típico de roca baja de 26 a 18 y un abordaje de 8 a 6). Se ve la franja dorada.

Con el barco ya completo (**nivel 12/12**), los puntos de taller **siguen sumando** a su saldo y al hall de la fama: no se pierden por no tener mejoras que comprar. Al reunir **100 puntos con el barco a tope** —unas 9 victorias o 17 regatas medias— el barco gana la marca de **◆ leyenda**: una **franja plateada permanente en la vela**, visible en selección, en regata (también sobre la vela dorada de campeón y en el pecio) y en el hall. La marca se guarda por barco y no se pierde.

## Desbloqueo de barcos

Al principio solo puedes elegir los tres barcos más humildes de la flota: **Temporal, Taka-Tak y Sígame**. El resto aparece en la selección con candado 🔒 y la pista de cómo se gana, de débil a fuerte:

| Barco | Se desbloquea |
|---|---|
| Tramontana | Podio en una regata |
| Gavira | Ganar una regata |
| Pinto | 3 podios en regata |
| Perla Negra | Ganar 3 regatas |
| Gitano | Podio en un campeonato |
| Flecha | Ganar un campeonato |
| Quesos Pedro Díaz | Ganar el campeonato con 3 barcos distintos |

Los rivales navegan con toda la flota desde el primer día; el candado es solo para elegir barco. El desbloqueo se anuncia al terminar la regata o el campeonato y queda guardado en el navegador. Si ya tenías un barco mejorado, con puntos o con trofeos de antes de este sistema, sigue siendo tuyo.

Y hay un **onceavo barco secreto**: en la selección sale con **?** y candado, sin nombre ni estadísticas. Es el **Cala**, antiguo Rosamar de los Montalbán, rival histórico del Pinto, con la base más alta de la flota (VEL, CEN, MAN y CAS a 3 de serie) y el único que, con todas las mejoras del taller, llega a perfecto: 6/6/6/6. Ningún otro barco alcanza el 6 en todo ni a tope. Se consigue **ganando un campeonato con cada uno de los diez barcos** como mínimo. Al elegirlo sustituye a un rival en la parrilla, que sigue siendo de diez en una línea.

## La flota

Diez barcos de la vela latina de 21 palmos del CN Santa Lucía, cada uno con su casco, su vela y su carácter:

| Barco | Año | CAS | De serie |
|---|---|---|---|
| Flecha | 1958 | 2 | Equilibrado, buena velocidad |
| Perla Negra | 1954 | 3 | Maniobra fina, ceñida justa |
| Pinto | 1940 | 3 | El decano; ciñe como ninguno |
| Temporal | | 1 | Rápido, timón perezoso |
| Gitano | 1958 | 2 | Buena ceñida, todo en su sitio |
| Gavira | | 3 | Ágil, necesita taller para correr |
| Tramontana | | 1 | Velocidad y ceñida, giro lento |
| Taka-Tak | | 2 | Corre en largos, sufre ciñendo |
| Sígame | | 1 | Maniobrable y constante |
| Quesos Pedro Díaz | | 2 | Ceñida y maniobra, lento de serie |

Los rivales navegan con la misma física, las mejoras de su barco y distinta pericia: unos ciñen finos, otros viran tarde o llevan el rumbo imperfecto y se despistan de vez en cuando, sin ser imposibles. Si quedan aproados, dejan caer la proa por la banda de caída, recuperan arrancada y vuelven a la pelea, también pegados a un borde.

## Mapas con semilla

Cada regata genera un **mapa al azar**: boyas y entre **3 y 5 rocas** con distancia mínima entre ellas y de la salida, para que ningún mapa sea imposible ni regalado. La **semilla** del mapa se ve en la cuenta atrás y al final de la regata: misma semilla, mismo mapa y misma parrilla, con el mismo número de rocas en el mismo sitio.

Para la revancha, abre un enlace con semilla, por ejemplo `https://kr0n7.github.io/sail/?semilla=832681`: al entrar, la semilla queda lista para la próxima regata 1P y se consume al zarpar. Sin enlace, el mapa sale al azar.

Al terminar una regata o el campeonato, el botón **Compartir** manda tu puesto, tiempo, **clasificación completa**, semilla y enlace directo de revancha (o lo copia al portapapeles si el navegador no ofrece compartir). La clasificación viaja en el texto compartido y el enlace reproduce el mapa para quien lo abra.

## Controles

**Teclado**

- J1: flechas **◀ ▶** para virar. J2: **A / D**.
- Menús: **↑ ↓** y **ENTER** en modos; flechas y **ENTER** al elegir barco; **H** abre el hall de la fama; **ESC** vuelve.
- Regata: **P** o **ESC** pausa, **R** reinicia, **I** instrucciones.

**Móvil**

- 1 jugador: mantén pulsado **◀** o **▶**, o cada mitad del campo, para virar. Al soltar, el timón vuelve a crujía.
- 2 jugadores: J2 usa los timones verdes de la izquierda y J1 los amarillos de la derecha; también valen los cuartos de pantalla, cada jugador su mitad.
- Pausa, sonido y pantalla completa van integrados abajo, discretos. Se puede añadir a la pantalla de inicio.

## Música

Chiptune marinera original generada por código con WebAudio, sin ficheros de audio: melodía de onda cuadrada con bajo y arpegio, efectos de boya, roca, victoria y agua al hundirse. Nada suena hasta el primer toque, y el botón de sonido silencia música y efectos. En iPhone suena aunque esté puesto el interruptor de silencio.

## Tecnología

Un solo `index.html` autocontenido: HTML, CSS y JavaScript sin dependencias ni build. Gráficos en canvas con pixel art dibujado por código, física de vela con polar de velocidad por ángulo al viento, viento con deriva lenta, régimen y rachas, rivales con IA de bordos a barlovento, y progreso guardado en el navegador. El manifiesto y el icono permiten instalarlo como aplicación web.

## Ejecutar en local

```bash
git clone https://github.com/kr0n7/sail.git
cd sail
```

Y abre `index.html` en el navegador. Si prefieres servirlo:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Estructura del repositorio

```
index.html          El juego completo, en un solo fichero
manifest.webmanifest  Manifiesto para instalar como app web
icon.svg            Icono
CAMBIOS-RPG-2P.md   Notas de los modos, el taller y el 2 jugadores
LICENSE             Licencia MIT
```

La rama **`sailmaniac-rpg`** guarda el desarrollo del taller RPG, los dos jugadores y los mapas con semilla antes de su fusión a `main`. La versión publicada en GitHub Pages sale de `main`.

El juego nació como simulación en Python/pygame y creció hasta esta versión web, que es la que se mantiene.

## Licencia

MIT. Ver [LICENSE](LICENSE).
