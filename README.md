# Sailmaniac 8-bit

Regata retro de vela latina de 21 palmos del CN Santa Lucía (Cartagena): 8 boyas en orden, viento del Mar Menor que rola despacio como el de verdad y la flota al completo de rivales.

Elige tu barco entre Flecha, Perla Negra, Pinto, Temporal, Gitano, Gavira, Tramontana, Taka-Tak, Sígame y Quesos Pedro Díaz. Las otras nueve salen a regatear contigo, con clasificación en directo.

## Jugar

En el navegador, sin instalar nada: abre `index.html` o la versión publicada en GitHub Pages.

En el móvil es totalmente jugable: timón táctil grande, sin scroll, pantalla completa al girar y opción de «añadir a pantalla de inicio».

## Cómo se navega

- **Timón**: flechas ◀ ▶ o A/D en teclado; botones táctiles en móvil. Al soltar, el timón vuelve a crujía.
- El viento se nombra como aquí: Tramontana, Gregal, Levante, Jaloque, Mediodía, Lebeche, Poniente y Mistral. La rosa de los vientos de la esquina indica de dónde sopla y tu rumbo, con previsión de rolada.
- La velocidad depende del punto de navegación: máximo en largo, menos ciñendo y nada aproado. Si te quedas aproado sin arrancada, el timón no manda: deja caer la proa a sotavento hasta coger viento, como en el agua.
- Las rocas penalizan. La virada cuesta arrancada. Sin velocidad no hay gobierno.

## Versión original en Python

El juego nació como simulación en Python/pygame (`menu.py` + `juego.py`, fuente PressStart2P en `assets/`):

```bash
git clone https://github.com/kr0n7/sail.git
cd sail
pip install pygame
python menu.py
```

## Licencia

MIT. Ver `LICENSE`.
