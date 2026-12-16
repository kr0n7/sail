# Sailmaniac: modos, taller RPG, 2 jugadores y récords

Implementado sobre `index.html` sin cambiar la física de viento/vela ni el
aspecto base (las mejoras son multiplicadores pequeños sobre la misma polar).

## Qué hay nuevo
1. **Pantallas**: Press Start → selección de modo (1 jugador, 2 jugadores,
   campeonato 10 regatas, taller) → elegir barco con stats visibles
   (VEL/CEN/MAN y nivel) → regata → resultados con tabla y puntos →
   taller entre regatas → podio con premios en campeonato.
2. **Mapas con semilla**: boyas y 5 rocas aleatorias con distancias mínimas
   (como antes) generadas con RNG con semilla (mulberry32); la semilla se ve
   en la cuenta atrás y al final de la regata.
3. **Taller RPG**: cada regata da puntos de taller según puesto
   (25-18-15-12-10-8-6-4-2-1) a cada jugador humano. Mejoras por barco,
   niveles 0-3, coste 10/20/35: vela (portantes), quilla (ceñida y menos
   abatimiento), timón (giro y salida del aproado), casco (rocas penalizan
   menos). Se ven: vela más grande, franja dorada y quilla. Guardado en
   `localStorage` (`sailmaniac-profile-v1`).
4. **2 jugadores**: pantalla compartida, mismo viento, 8 rivales IA.
   J1 flechas ◀ ▶ (marco amarillo), J2 A/D (marco verde). En móvil, cuartos
   de pantalla: mitad izquierda J2, derecha J1. Puntos y taller por jugador.
5. **Récords**: mejor tiempo, victorias y nivel máximo de flota, visibles en
   la pantalla de modo y guardados en el perfil.

## Cómo probarlo
- Abrir `index.html` en el navegador (o servir la carpeta) y pulsar PRESS START.
- 1P: regata suelta; al terminar, 🔧 TALLER y comprar una mejora.
- 2P: elegir barco J1, luego J2; flechas contra A/D.
- Campeonato: 10 regatas, taller entre ellas, podio final.

## Pruebas hechas
Arnés headless en Node con DOM simulado: arranque, Press Start, 1P jugable,
fin de regata con semilla y puntos de taller, compra de vela (gasta 10,
sube nivel, persiste), 2P con inputs separados y 8 IA, victoria J2,
récords. Sin errores JS. Audio iOS (touchend/click, buffer silencioso,
sesión playback), layout móvil y rosa de vientos intactos.

No publicado en GitHub: pendiente del OK de Javier.
