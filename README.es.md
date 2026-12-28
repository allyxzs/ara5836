# 🌌 ARA 5836 · Organizador · Cielo Profundo

[![CI](https://github.com/allyxzs/ara5836/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5836/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5836/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5836/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5836/)

## Acerca de
Agente local-first y trilingüe de cielo nocturno para **Cielo Profundo** en el rol de **Organizador**. **Función:** Planificador de objetos Messier por mes. Organiza registros, equipos, listas y responsabilidades.

- 🌌 Planificador de objetos Messier por mes
- 🌌 Cielo Profundo: mantén registros ordenados por grupo y fecha
- 🌌 Prepara linterna roja, ropa abrigada y tu lista
- 🌌 Registra lo que viste y revisa la sesión después

## Captura
![ARA 5836 screenshot](docs/screenshot.png)

## Demostración
![ARA 5836 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad, seguridad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Seguridad del cielo: nunca mires directo al Sol; observación solar solo con filtro solar certificado. Herramienta educativa, sin sustituir pronósticos oficiales ni orientación de observatorios.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara5836.cr` with specs in `spec/ara5836_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
