# bs-battlelog-coaching

Registro de partidas de Brawl Stars Competitivo y fuente oficial del coach de drafteo del trío Angel, Alejandro y Sergio.

## Estructura

- `skill/SKILL.md` — versión oficial de la skill `coach-brawl-stars` (instrucciones del coach + roster).
- `partidas/AAAA-MM.md` — una entrada por partida, agrupadas por mes.
- `capturas/` — screenshots de las estadísticas finales, nombrados `AAAA-MM-DD_HHMM.png`.
- `lecciones.md` — lecciones resumidas a partir de las partidas; se copian a la skill con "actualiza la skill".

## Flujo

1. Al terminar una partida se manda el screenshot de estadísticas finales → se anota en la memoria de Claude (funciona en cualquier chat, incluso por voz).
2. Justo después de cada partida (y también con "respalda las partidas") las entradas pendientes de la memoria se pasan a `partidas/` (y las capturas a `capturas/` si están disponibles como archivo).
3. Con "actualiza la skill" se resumen las lecciones en `lecciones.md` y en `skill/SKILL.md`, y se refresca el roster desde Brawlify.

## Formato de una entrada

```markdown
### 2026-12-02 23:50 — Victoria — Atrapagemas / Hard Rock Mine
- Baneos: Kenji, Gray, Lou, Melodie, Mandy, Byron
- Nosotros: Angel (Gene), Alejandro (Griff), Sergio (Tara)
- Rivales: Piper, Emz, Gale
- Star Player: Angel (Gene)
- Datos: Angel 8 kills / 2 muertes; Sergio 31k daño
- Lección: abrir con Tara funcionó contra trío de control.
- Captura: capturas/2026-12-02_2350.png
```
