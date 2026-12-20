# NOTICE — "FenixFelix Port"

SurvivalCraft 2 – unofficial PS Vita port.
Original port: **FenixFelix**.

## Credit required (additional term under GPL-3.0, section 7(b))

This project is licensed under the GNU General Public License v3.0 (see `LICENSE`),
with the following additional term, as permitted by section 7(b) of the GPL-3.0:

> Any copy, fork, modified version or redistribution of this code, and any build
> or binary made from it, must:
> 1. keep this NOTICE file and the credit notices at the top of the source files; and
> 2. give clear, visible credit to **"FenixFelix"** as the author of the original
>    port, in its README / release description and, where the program shows credits
>    or an opening screen, inside the program itself.

## The game is not included

SurvivalCraft 2 is © Candy Rufus Games / Kaalus. This repository contains **no**
game code or game assets. To play, you need your own copy of the game
(Android APK, version 2.2.10.4).

## Built on

- **vita-mono-port** by duro (https://github.com/Duro02/vita-mono-port) — MIT License.
  The Mono-on-Vita runtime layer (vita-shim, launcher base, Mono patches) this port runs on.
  Copyright (c) 2026 duro. See the MIT license text in that repository.

## Third-party components

- Mono runtime and class libraries — MIT License
- vitaGL (Rinnegatamante) — GNU LGPL v3
- curl — curl License (MIT-style)
- Mbed TLS — Apache License 2.0
- zlib — zlib License
- Mozilla CA certificate list (via certifi) — Mozilla Public License 2.0
- DejaVu Sans font (setup screen) — Bitstream Vera / DejaVu license
- Space Grotesk font (Florian Karsten) — SIL Open Font License 1.1
- gl/zhelper.c — based on Mono's support/zlib-helper.c (MIT)
- patches/mono-vita.patch — changes to Mono 6.12 (MIT) for the PS Vita

## Development

This port was developed by FenixFelix with the help of Claude (Anthropic), an AI assistant.
