# SurvivalCraft 2 for PS Vita — FenixFelix Port

Unofficial port of **SurvivalCraft 2** (Android, version **2.2.10.4**) to the PlayStation Vita.
Original port: **FenixFelix**.

> SurvivalCraft 2 is © Candy Rufus Games / Kaalus. This project is not affiliated with or endorsed by them.
> **No game code or game assets are included.** You need your own copy of the game.

[Português abaixo](#português)

## Features

- Runs the original game code on the Vita (Mono runtime + vitaGL), 30 fps locked most of the time
- Automatic first-run setup: the port extracts what it needs from **your own APK**, checked by SHA-256
- Community content (worlds, texture packs, furniture) download over HTTPS with certificate verification
- Physical controls, saved settings, Vita-tuned default graphics
- Background terrain updates, spread-out creature spawning and background JIT warm-up to reduce stutter

## Requirements

- PS Vita / PS TV with HENkaku/Ensō and the usual homebrew plugins
- `libshacccg.suprx` (shader compiler) installed
- Your own **SurvivalCraft 2 Android APK, version 2.2.10.4**. Other versions will not work.

## Installation

1. Install `SurvivalCraft2_Vita_FenixFelix_v1.0.vpk` with VitaShell.
2. Copy your APK (any file name ending in `.apk`) to `ux0:data/SurvivalCraft2/`.
3. Start the game. On the first run a setup screen extracts the game files from your APK (a few seconds).
   After that you may delete the APK.

Saves, settings and logs are all in `ux0:data/SurvivalCraft2/`.

## Known limitations

- Worlds made in newer game versions (format newer than 2.2) cannot be opened — a limitation of game version 2.2.10.4.
- Some old texture packs may show glitches.
- Sleeping speeds up time and the frame rate drops while the screen is dark; this is how the game fast-forwards the night.
- Big firework shows and large explosions can briefly drop the frame rate.

## Troubleshooting

If something goes wrong, open an issue and attach `vita.log`, `launcher.log` and `Game.log` from `ux0:data/SurvivalCraft2/`.

Optional switches (create an empty file with this name in `ux0:data/SurvivalCraft2/` to go back to the original game behaviour):
`terreno_sincrono.txt`, `receitas_original.txt`, `blocos_original.txt`, `bichos_original.txt`, `internet_original.txt`.

## Building

Building is advanced and needs a specific toolchain:

- VitaSDK built for the soft-float ABI used by the Mono build
- [vita-mono-port](https://github.com/Duro02/vita-mono-port) by duro
- Mono 6.12 source with `patches/mono-vita.patch` applied, built for `arm-vita-eabi`
- vitaGL, curl 8.11.1 and mbedTLS 3.6.2 built for the Vita
- `mcs` (Mono C# compiler) on the host

Then set `VITASDK`, `VMP`, `MONO`, `VNET` and `BCL` and run `build.sh` (see the comments at the top of the script).

## License and credits

GPL-3.0 with an additional attribution term: forks and modified versions must keep the credit to **FenixFelix**
(see `LICENSE` and `NOTICE.md`). Third-party components and their licenses are listed in `NOTICE.md`.

Built on **vita-mono-port** by duro (MIT). Developed by FenixFelix with the help of Claude (Anthropic).

---

## Português

Port não oficial do **SurvivalCraft 2** (Android, versão **2.2.10.4**) para PS Vita. Port original: **FenixFelix**.

> SurvivalCraft 2 é © Candy Rufus Games / Kaalus. Este projeto não tem ligação nem aprovação deles.
> **Nenhum código ou arquivo do jogo está incluído.** Você precisa da sua própria cópia do jogo.

**Como instalar**

1. Instale o `SurvivalCraft2_Vita_FenixFelix_v1.0.vpk` pelo VitaShell.
2. Copie o seu APK (qualquer nome terminado em `.apk`) para `ux0:data/SurvivalCraft2/`.
3. Abra o jogo. Na primeira vez, uma tela de preparo tira os arquivos do jogo do seu APK (alguns segundos). Depois disso o APK pode ser apagado.

**Requisitos:** Vita/PS TV com HENkaku/Ensō, `libshacccg.suprx` instalado e o seu próprio APK do SurvivalCraft 2 **versão 2.2.10.4** (outras versões não funcionam).

**Limitações conhecidas:** mundos de versões mais novas do jogo não abrem; alguns pacotes de textura antigos podem ter falhas; ao dormir o fps cai enquanto a noite passa (a tela fica escura); fogos de artifício e explosões grandes podem derrubar o fps por alguns instantes.

**Problemas?** Abra uma issue com `vita.log`, `launcher.log` e `Game.log` de `ux0:data/SurvivalCraft2/`.

**Licença:** GPL-3.0 com termo adicional de crédito obrigatório a **FenixFelix** (veja `LICENSE` e `NOTICE.md`). Feito sobre o **vita-mono-port** de duro (MIT). Desenvolvido por FenixFelix com ajuda do Claude (Anthropic).
