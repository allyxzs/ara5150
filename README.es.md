# Planificador de Consolas Clásicas · ARA 5150

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5150/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5150/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planificador de Consolas Clásicas logo">

**Planificador local de consolas clásicas con metas, tareas, plazos y recordatorios en el dispositivo.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planificador local de consolas clásicas con metas, tareas, plazos y recordatorios en el dispositivo. La demo es offline y determinista: misma entrada, misma salida, siempre.

- El plazo se vuelve un número semanal: niveles o sesiones restantes divididos por las semanas de juego. Ajusta el ritmo, nunca el descanso de manos, ojos y espalda.
- Las consolas clásicas merecen un diario de estantería: cables etiquetados, capacitores revisados y baterías de guardado anotadas antes de que un cartucho querido olvide.
- El progreso es información, no presión: una semana de juego más lenta es un dato para el plan, y el descanso de manos, ojos y espalda va antes que la prisa por el plazo.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tus partidas, notas, referencias o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:51500> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Consolas clásicas planificadas** = `20.0`
- **Ya hecho** = `5.0`
- **Hecho por semana** = `1.0`
- **Semanas del plan** = `6.0`

Salidas:

- **Falta hacer**: `15.0`
- **Necesario por semana**: `2.5`
- **Proyección al plazo**: `11.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara5150 demo
Classic Consoles Planner
{"agent": "ara5150", "name": "Classic Consoles Planner", "inputs": [20.0, 5.0, 1.0, 6.0], "result": [15.0, 2.5, 11.0, 25.0]}
$ ./bin/ara5150 calculate 20.0 5.0 1.0 6.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara5150","port":51500}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus páginas, escenas y notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo. Sin apuestas y sin dinero real: registros, rankings y récords personales son solo notas de juego. Contenido de juegos protegidos solo como referencia breve; juega y comparte solo lo tuyo o licenciado para ti. Las consolas clásicas merecen un diario de estantería: cables etiquetados, capacitores revisados y baterías de guardado anotadas antes de que un cartucho querido olvide.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (51xx · Videojuegos, Mundos Digitales y Juego).
