# Sailmaniac

**Vela latina de 21 palmos · CN Santa Lucía**

Una regata retro de 8 bits en el Mar Menor: diez barcos de la flota de Santa Lucía, ocho boyas en orden, viento que rola despacio como el de verdad y la obligación de navegar bien para ganar. De popa vuelas; de proa al viento te paras.

**[▶ Jugar en el navegador](https://kr0n7.github.io/sail/)**

Sin instalar nada, en escritorio y en móvil. En móvil se juega a pantalla completa, con timón táctil.

## Versión 1.0

**Sailmaniac v1.0** (diciembre de 2026) es la primera versión completa del juego. La versión se ve en la esquina de la pantalla de inicio y al final de las instrucciones.

La 1.0 incluye:

- **Física de vela de verdad**: velocidad por ángulo al viento, viradas que cuestan arrancada, zona muerta de proa al viento y quedarse aproado como problema real. El viento rola despacio, entra a rachas, lleva sus nombres mediterráneos y se anuncia con previsión de rolada.
- **La flota de Santa Lucía**: los diez barcos de vela latina de 21 palmos, cada uno con su casco, su vela, sus estadísticas de serie y su carácter; los rivales navegan con la misma física y distinta pericia. Para el jugador se desbloquean ganando cosas, desde los tres más humildes, con un onceavo barco secreto, el único que con el taller a tope llega a estadísticas perfectas.
- **Modos completos**: 1 jugador, 2 jugadores en pantalla compartida con timones propios en móvil, y campeonato de 10 regatas con podio que se guarda solo para continuar donde lo dejaste.
- **Taller RPG por barco**: puntos y mejoras pertenecen al barco, no al patrón, y se conservan entre modos. Vela, quilla, timón y casco en niveles 0 a 3, con estadísticas base bajas (VEL, CEN, MAN y CAS) que solo crecen en el taller.
- **Mapas con código**: boyas y entre 3 y 5 rocas al azar en cada regata; mismo código **MAPA**, mismo mapa y misma parrilla, para la revancha. El código se escribe en **MAPA:**, en la selección de modo, o entra desde un enlace `?mapa=NNNNNN` (los antiguos `?semilla=` también funcionan), y el resultado se comparte con puesto, tiempo, clasificación completa y enlace directo.
- **Integridad de casco y hundimientos**: cada barco tiene su estadística CAS de serie (75, 100 o 125 de integridad) y los choques dañan el casco en vez de restar tiempo, según la velocidad del golpe. A 0, el barco se hunde con su vela caída, sonido de agua 8-bit y pecio a la deriva del viento que sigue siendo un obstáculo, para toda la flota.
- **Presentación 8-bit**: pixel art, chiptune marinera, móvil a pantalla completa e icono para guardarlo como app.

## Cómo se juega

Pasa las **8 boyas en orden** antes que el resto de la flota. La boya que toca parpadea y suma **+6 segundos** al reloj.

Con viento por detrás vuelas; contra el viento, avanza en zigzag. De proa al viento te paras: si quedas aproado, deja caer la proa a un lado hasta coger viento. El viento cambia despacio, entra a rachas y el panel avisa de la rolada que viene. En la rosa, la flecha amarilla marca hacia dónde sopla y el círculo, de dónde viene.

Chocar daña el **casco**: una roca quita hasta **26** y abordar a otro barco, hasta **8** a cada uno. A **0**, el barco se hunde, queda a la deriva y sigue estorbando. Si te hundes tú, la flota termina la regata sin ti y tu puesto es el que quede al final, no el que llevabas.

## Modos

- **1 jugador:** una regata contra nueve rivales.
- **2 jugadores:** misma pantalla y mismo viento, con timones propios en móvil.
- **Trofeo Carabela de Plata:** 10 regatas, puntos acumulados y podio. Si cierras a mitad, puedes continuar donde lo dejaste. El campeón se lleva vela dorada, una estrella ★ y +1 nivel de taller gratis para su barco.
- **Taller:** mejora tus barcos.
- **Hall de la fama:** tus mejores tiempos, victorias, podios, puntos, barcos desbloqueados y estrellas.

## Barcos y taller

Cada barco tiene **VEL** (velocidad), **CEN** (ceñida), **MAN** (maniobra) y **CAS** (casco), bajos y distintos de serie. Al principio puedes elegir **Temporal, Taka-Tak y Sígame**; el resto se desbloquea ganando, y cada tarjeta con candado dice cómo. Hay también una tarjeta con **?** para quien sea campeón con cada vela.

Según tu puesto ganas **puntos de taller** para el barco que has usado (12-10-8-7-6-5-4-3-2-1). Mejora vela, quilla, timón y casco en tres niveles, por 10, 20 y 30 puntos. Las mejoras son del barco y se conservan en todos los modos. Con el barco a tope, reunir 100 puntos más le da la **◆ leyenda**: una franja plateada permanente en la vela. Los puntos siguen sumando sin techo y cada 250 más añade una muesca a la franja.

La flota de Santa Lucía: Flecha, Perla Negra, Pinto, Temporal, Gitano, Gavira, Tramontana, Taka-Tak, Sígame y Quesos Pedro Díaz.

## Compartir, revancha y guardado

Cada regata lleva su código **MAPA**. Escríbelo en **MAPA:**, en la selección de modo, y entra en **1 jugador** para repetirla. Al acabar puedes **compartir** tu resultado con la clasificación y un enlace de revancha: quien lo abra navegará el mismo mapa.

Tu progreso se guarda **en este navegador**: mejoras, puntos, desbloqueos, trofeos, récords y la Carabela en curso. Si borras los datos o juegas en otro navegador o dispositivo, empiezas de cero.

## Controles

- **Teclado:** J1 con flechas ◀ ▶; J2 con A / D. P pausa, R reinicia, ESC vuelve.
- **Móvil 1P:** mantén pulsado ◀ o ▶, o cada mitad del campo.
- **Móvil 2P:** J2, timones verdes a la izquierda; J1, amarillos a la derecha.

## Música

Chiptune marinera y efectos de boya, roca, victoria y agua al hundirse. Nada suena hasta el primer toque; el botón de sonido lo silencia todo.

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

La rama **`sailmaniac-rpg`** guarda el desarrollo del taller RPG, los dos jugadores y los mapas con código antes de su fusión a `main`. La versión publicada en GitHub Pages sale de `main`.

El juego nació como simulación en Python/pygame y creció hasta esta versión web, que es la que se mantiene.

## Licencia

MIT. Ver [LICENSE](LICENSE).
