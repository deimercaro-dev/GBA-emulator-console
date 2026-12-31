<img src="docs/capturas/social.png" alt="GBA Emulator Console. Juegos de Game Boy Advance en tu escritorio y en tu navegador." width="100%">

# GBA-emulator-console

Un emulador de Game Boy Advance escrito en Rust. Funciona en Windows, en Linux y en el navegador.

[![CI](https://github.com/deimercaro-dev/GBA-emulator-console/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/deimercaro-dev/GBA-emulator-console/actions/workflows/ci.yml)

[Abrirlo en el navegador](https://deimercaro-dev.github.io/GBA-emulator-console/) · [Descargar](https://github.com/deimercaro-dev/GBA-emulator-console/releases) · [Ejecutarlo desde el código](#ejecutarlo-desde-el-código) · [Cómo funciona](#cómo-funciona) · [Documentación](#documentación) · [Read in English](README.md)

![El juego Symbol★Merged en el emulador: una estrella camina, salta y abre una puerta con un interruptor](docs/capturas/gameplay.webp)

<sub>Juego: <a href="https://github.com/copyrat90/sym_merged">Symbol★Merged</a>, una demo casera y gratuita de Guyeon Yu. Sus gráficos tienen licencia <a href="https://creativecommons.org/licenses/by-nc/4.0/deed.es">CC BY-NC 4.0</a>. No está incluido en este repositorio.</sub>

> **Estado.** La versión 0.1.0 ejecuta juegos comerciales y caseros; mira el [registro de pruebas](docs/PRUEBAS.md). Los mandos no se han probado con uno físico, y falta comprobar el guardado propio de más juegos.

## Qué hace

- **Abre tus juegos rápido.** Elige una carpeta y se convierte en tu biblioteca. También puedes arrastrar un archivo a la ventana.
- **Se juega a tu manera.** Usa el teclado o un mando USB o Bluetooth, y cambia cualquier botón.
- **Guarda en cualquier momento.** Cada juego tiene cuatro ranuras, además de la partida que guarda el propio juego.
- **Ajusta la imagen.** Escala, estira, suaviza, añade líneas de barrido, gira o pon pantalla completa.
- **No necesita la BIOS de Nintendo.** Incluye una libre de [Cult-of-GBA](https://github.com/Cult-of-GBA/BIOS).

| Inicio y biblioteca | Controles |
|---|---|
| ![Pantalla de inicio con botones para abrir un juego, elegir una carpeta y probar la demo](docs/capturas/home.webp) | ![Ventana de ajustes con la tecla de cada botón, sobre un juego en marcha](docs/capturas/settings.webp) |

## Cómo funciona

```mermaid
flowchart LR
    IN["Teclado<br/>y mandos"] --> APP["gba-app<br/>ventana, biblioteca, ajustes"]
    APP -- "botones" --> CORE["gba-core<br/>un cuadro cada vez"]
    CORE -- "imagen y sonido" --> APP
    CORE --> UP["rustboyadvance-ng<br/>procesador, gráficos, audio"]
    APP --> DISK[("Partidas<br/>disco o navegador")]
```

- **El núcleo de emulación es un proyecto de código abierto.** Este repositorio se apoya en [rustboyadvance-ng](https://github.com/michelhe/rustboyadvance-ng), de Michel Heily, copiado en `vendor/` con sus arreglos y cambios [documentados uno a uno](vendor/rustboyadvance-ng/PARCHES.md).
- **La app nunca toca ese núcleo directamente.** Habla con `gba-core`, una capa pequeña sin acceso a disco ni a ventanas. Por eso el mismo código funciona en el escritorio y en el navegador.
- **Cada ejecutable se abre antes de publicarse.** El proceso de publicación arranca cada uno durante 15 segundos y se detiene si se cierra.

## Ejecutarlo desde el código

Necesitas [Rust](https://rustup.rs) 1.95 o posterior. En Linux, instala antes las [librerías del sistema](docs/INSTALACION.md).

```bash
git clone https://github.com/deimercaro-dev/GBA-emulator-console.git
cd GBA-emulator-console
cargo run -p gba-app --release
```

La [versión web](https://deimercaro-dev.github.io/GBA-emulator-console/) necesita un teclado y un archivo de juego tuyo, que no sale de tu navegador.

Pulsa **Probar la demo** para usarlo sin un juego. Las teclas por defecto son las flechas, `X` para A, `Z` para B, `A` y `S` para L y R, y `Enter` para Start.

## Documentación

| Guía | Qué cuenta |
|---|---|
| [Instalación](docs/INSTALACION.md) | Descargas, requisitos y dónde encontrar juegos libres |
| [Uso](docs/USO.md) | Controles, partidas, sonido e imagen |
| [Versión web](docs/WEB.md) | Cómo compilarla para el navegador |
| [Arquitectura](docs/ARQUITECTURA.md) | Capas, diagramas y decisiones de diseño |
| [Pruebas](docs/PRUEBAS.md) | Juegos probados y límites conocidos |
| [Roadmap](docs/ROADMAP.md) | Qué está hecho y qué viene después |
| [Contribuir](CONTRIBUTING.md) | Entorno, ramas y commits |

Es el segundo paso de una serie que empezó con [replica-NES](https://github.com/deimercaro-dev/replica-NES).

## Licencia

[MIT](LICENSE). El núcleo y la BIOS de terceros conservan sus propias licencias MIT.

Este proyecto no está afiliado a Nintendo. No incluye juegos comerciales ni la BIOS de Nintendo.
