# ARA 2663 — Cronista de las Estaciones · Glaciares

![ARA 2663](docs/banner.svg)

**ARA 2663** es un agente local-first y trilingüe (EN/PT/ES) de tierra y clima, en la voz de un **cronista de las estaciones** que sigue el ritmo estacional de los **glaciares**: acumulación de invierno, deshielo de primavera, ablación de verano, primera nieve de otoño y la memoria larga que el hielo guarda de cada año.

## Qué hace
- Registra el ciclo estacional del glaciar: nevadas, línea de nieve, escorrentía de deshielo, fechas de primera/última nieve y balance de masa por estación.
- Compara el año actual con años anteriores sin confundir un invierno nevado con una recuperación del glaciar.
- Mantiene todo local: abre `index.html` en el navegador, sin cuenta, sin subidas y sin red obligatoria.
- Interfaz completa en inglés, portugués (pt-BR) y español, con paridad probada.

## Cómo usar
1. Abre `index.html` localmente o la versión de GitHub Pages.
2. Elige EN, PT o ES.
3. Registra observaciones estacionales fechadas con fuente y altitud.
4. Revisa el resumen del año hidrológico y exporta lo que quieras conservar.

Consulta la [guía detallada](docs/guide.md) y los [escenarios de uso](examples/scenarios.md).

## Pruebas
```bash
node tests/run.mjs
```

## Límites
Este agente organiza observaciones y narrativa estacional; no sustituye servicios meteorológicos oficiales, mediciones de balance de masa ni guías de montaña. Cita siempre fuente, fecha y altitud.

## Licencia
MIT — consulta [LICENSE](LICENSE).
