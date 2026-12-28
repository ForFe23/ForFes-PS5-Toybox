# 🧰 ForFes PS5 Toybox

**Stop searching. Start playing.** A compact reference for the payloads on my PS5 Slim and GTA VI setup.

**PS5 Slim CFI-2115 · FW 14.40 JB · GTA VI PPSA01547 / 01.003.001 · 60 Hz**

**Recommended release: v1.0.1 — only the 12 payloads in my PS5 Payload Manager.** Internal services, cached binaries and alternative builds are excluded. Each ELF matches the previous reference bytes, including the tested ForFes v2.1. The older v1.0.0 release is superseded and should not be used.

## Payloads

| Payload | What it does | Download / source |
|---|---|---|
| ElNino Autoloader | Starts the configured payloads after jailbreak; avoids launching them one by one. | [eymenhuda · Releases](https://github.com/eymenhuda/elnino-autoloader/releases) |
| Kstuff | Compatibility/support layer for homebrew on supported firmware. | [EchoStretch project · Releases](https://github.com/EchoStretch/kstuff/releases) (exact build unverified) |
| nexHEN | Homebrew toolbox, plugins and console utilities. | [ItsJokerZz · Releases](https://github.com/ItsJokerZz/nexHEN/releases) |
| ShadowMountPlus | Manages mounting of your legitimate local game backups. | [drakmor · Releases](https://github.com/drakmor/ShadowMountPlus/releases) |
| nanoDNS | Local DNS proxy for console networking. | [drakmor · Releases](https://github.com/drakmor/nanoDNS/releases) |
| PS5-Tools | Web interface for payloads, files, saves and services. | [maxjivi05 · Releases](https://github.com/maxjivi05/PS5-Tools/releases) |
| PS5Debug NG | Debugging support for compatible homebrew tools. | [Pharaoh2k · Releases](https://github.com/Pharaoh2k/ps5debug-NG/releases) |
| Garlic SaveMgr | Manage and back up your own saved games. | [earthonion · Releases](https://github.com/earthonion/garlic-savemgr/releases) |
| Breeze | Fan curve control, live CPU/GPU temperatures and cooling presets. | [Breeze · Releases](https://github.com/MiladRTX/Breeze/releases) |
| MAP V2 | GTA VI story-mode trainer and companion features. The reference filename is map_1442_v2.elf. | [map by tzc / re4re43 · Releases](https://github.com/re4re43/map/releases) (archived; exact release unverified) |
| Kacpers ViceTuner v2.7.3 | GTA VI performance, visual adjustments and frame generation options. | Idk where i downloaded it :p srry but its GOOOOOD — credits KacperFR; no verified original download currently. |
| **ForFes-firstperson v2.1 Resident** | Standalone first person; detects each new game session automatically. | [Instructions and credits below](#forfes-firstperson-v21-resident) |

**[Download the 12 selected ELF files — v1.0.1 Releases](https://github.com/ForFe23/ForFes-PS5-Toybox/releases/tag/v1.0.1)** — each ELF is an individual asset. The release includes [SHA256SUMS.txt](https://github.com/ForFe23/ForFes-PS5-Toybox/releases/download/v1.0.1/SHA256SUMS.txt) for the published files. The upstream links in the table remain the source for documentation, updates and credits.

## Quick setup

1. Match console firmware and game version. Back up your own saves. Use the existing authorized jailbreak/homebrew setup.
2. Download the reference binaries from the [published release](https://github.com/ForFe23/ForFes-PS5-Toybox/releases/tag/v1.0.1) or compatible updates from upstream. Compare SHA-256 against the release checksum file for the published files. A mismatch means the bytes differ; it does not establish whether the newer build is compatible.
3. Use the existing loader or PS5-Tools Payload Manager. Avoid running two versions of the same payload or two mods that patch the same game feature. Respect each upstream project's required startup order and dependencies. The backup did not capture the precise autoload order or configurations.
4. Test payloads individually before enabling autoload. Keep all gameplay mods in offline story mode. Do not expose debug or network services to the public internet.

### 60 Hz / frame generation

The reference console was configured for 60 Hz output with VRR off. For a 60 Hz display, if the installed ViceTuner/FGNG build supports it, start with MOTION 30 → 60 and only one frame generator enabled at once. Keep HUD protection on and the queue at the default (2) as a starting point. Follow the generator's prerequisites (including 4K output where required). Generated frames are not native frames; performance and latency depend on the scene. This is a suggested starting point, not a configuration export or a verified stutter-free benchmark.

https://github.com/ForFe23/ForFes-PS5-Toybox

## ForFes-firstperson v2.1 Resident

**Last payload, single purpose:** first person only. Adapted from Leonida Enhanced Edition; no weather, FOV, FPS or visual changes. The maintainer confirmed v2.1 on PS5 Slim FW 14.40 / PPSA01547 / 01.003.001, including the session-reopening improvement; 41 local mock checks passed.

**How to use:**
1. Start the compatible homebrew environment. Load ForFes-firstperson v2.1 once using your existing ELF loader, before opening GTA VI or while it is open.
2. Enter story mode. Wait for ForFes-firstperson's native notification that the patch was applied.
3. Press **R3 + D-pad Right** on foot to switch camera.
4. Close and reopen GTA VI normally. The resident monitor detects a new process, waits for the game/player and applies once again. No need to resend until you reboot the console or stop the monitor.
5. Never load v2.0 and v2.1 together. If you need to stop it, create an empty stop.txt under /data/firstperson-01547/; remove it before relaunching. This stops monitoring, not a patch already applied to the current game. Closing the game removes the in-memory patch.

Target filename: **ForFes-firstperson_14.40_PPSA01547_01.003.001_v2.1.elf**.

**[Download ForFes-firstperson v2.1 Resident (.elf)](https://github.com/ForFe23/ForFes-PS5-Toybox/releases/download/v1.0.1/ForFes-firstperson_14.40_PPSA01547_01.003.001_v2.1.elf)**

SHA-256: `acd8c2bffd4b084548f82923eccf62aeb2a0f7cfd1afee5b96193bb4912574a8`. The original private snapshot contained v2.0; the public release contains the separately supplied, tested v2.1 ELF.

Special thanks to [Leonida Enhanced Edition / lowbit](https://github.com/lowbit/leonida-enhanced-edition), [VI-Patch / ZiZc3](https://github.com/ZiZc3/VI-Patch) and all original contributors. ForFes maintains the single-feature adaptation; the original camera patch is their work. Also thanks to the [PS5 Payload SDK](https://github.com/ps5-payload-dev/sdk) contributors.

---

[Published SHA-256 checksums](https://github.com/ForFe23/ForFes-PS5-Toybox/releases/download/v1.0.1/SHA256SUMS.txt) · [Credits & distribution](docs/CREDITS.md)

The repository's original snapshot inventory is historical, not a list of recommended payloads.

Unofficial. No affiliation with Sony, Rockstar Games or upstream maintainers. No game files or private configs are hosted here. The release contains the curated ELF files; redistribution authorization was confirmed by the maintainer. Respect upstream licenses; offline story mode only.
