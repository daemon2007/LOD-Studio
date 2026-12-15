# LOD Character Studio (`v0.3.2-beta`)

> **Unofficial, noncommercial community character importer and animation editor** for *The Legend of Dragoon* HD remaster *(formerly HD Pose Studio)*.  
> **Just want to play the HD game?** Download [**LOD HD Player (`v0.1.5-beta`)**](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.5-beta) instead.

Import custom rigged 3D **battle** models for **all nine playable characters** (Dart, Lavitz, Shana, Rose, Haschel, Albert, Meru, Kongol, and Miranda), refine poses and animations, inspect native PS1 actors, and test your changes in-game with the optional Companion runtime. Includes **Interactive Academy v26.1** built in.

> **Current Beta Scope:** Custom **battle** import, calibration, animation correction, packaging, and simultaneous in-game replacement work for **all 9 playable characters** (retaining each character's built-in HD weapon). Custom **field** replacement is currently **Dart only** (expanded 9-character field import is planned for `v0.3.3`).

---

## Which File Should I Download?

Download from the **[Latest Release (`v0.3.2-beta`)](https://github.com/daemon2007/LOD-Studio/releases/tag/v0.3.2-beta)**:

| File | Size | Do I need it? | What it is |
| --- | ---: | --- | --- |
| [**`LOD-Character-Studio-v0.3.2-beta-win64.zip`**](https://github.com/daemon2007/LOD-Studio/releases/download/v0.3.2-beta/LOD-Character-Studio-v0.3.2-beta-win64.zip) | 61.9 MiB | **Yes (Everyone)** | Main Studio app + bundled Java + Interactive Academy v26.1. |
| [**`M3-4B1_STUDIO_STARTER_ASSETS.zip`**](https://github.com/daemon2007/LOD-HD-Assets/releases/download/v0.1.0-beta/M3-4B1_STUDIO_STARTER_ASSETS.zip) | 43.7 MiB | **Yes (Everyone)** | Starter rigs & samples from [LOD-HD-Assets (`v0.1.0-beta`)](https://github.com/daemon2007/LOD-HD-Assets/releases/tag/v0.1.0-beta). |
| [**`LOD-Character-Studio-v0.3.2-beta-companion-win64.zip`**](https://github.com/daemon2007/LOD-Studio/releases/download/v0.3.2-beta/LOD-Character-Studio-v0.3.2-beta-companion-win64.zip) | 109.6 MiB | **Optional (In-game testing)** | Companion game runtime to play your packaged models, corrections, and Live Game. |

<details>
<summary><strong>Other Downloads (Standalone Academy, Source Archives &amp; Checksums)</strong></summary>

- `LOD-Character-Studio-v0.3.2-beta-academy-v26.1-learner.zip` (`14.2 MiB`) — Standalone offline Interactive Academy v26.1 (already bundled inside `win64.zip`).
- `LOD-Character-Studio-v0.3.2-beta-studio-source.zip` (`2.6 MiB`) — Studio source ([`v0.3.2-beta`](https://github.com/daemon2007/LOD-Studio/tree/v0.3.2-beta)).
- `LOD-Character-Studio-v0.3.2-beta-engine-source.zip` (`2.8 MiB`) — Companion Engine source ([`studio-v0.3.2-beta-live-engine`](https://github.com/daemon2007/LOD-HD-Player/tree/studio-v0.3.2-beta-live-engine)).
- `LOD-Character-Studio-v0.3.2-beta-companion-third-party-source.zip` (`74.6 MiB`) — Corresponding source for bundled companion libraries.
- `LOD-Character-Studio-v0.3.2-beta-SHA256SUMS.txt` — SHA-256 checksums for all release archives.

</details>

---

## Quick Start: Choose Your Setup

### Path A: Studio Only (Import, Pose & Interactive Academy)
*Java is bundled — no Player or separate Java installation is required.*

1. **Unzip Studio:** Extract `LOD-Character-Studio-v0.3.2-beta-win64.zip` into a new, writable folder with a simple path (for example, `C:\Tools\LOD-Character-Studio` — avoid `Program Files`, non-English characters, or extracting over an older Studio).
2. **Add Starter Assets:** Extract `M3-4B1_STUDIO_STARTER_ASSETS.zip` into the **same folder** containing `LOD Character Studio.exe`.
3. **Launch:** Double-click **`Launch Studio.cmd`** and select your extracted NTSC-U game `files` folder (the folder containing `SCUS_944.91`).
   - *Windows SmartScreen:* Beta binaries are unsigned. If prompted, click **More info → Run anyway**.
4. **Press `F1`** anytime inside Studio to open the bundled **Interactive Academy** lesson for the current panel.

### Path B: Test & Live-Preview Your Custom Characters In-Game (Optional)
*Requires Windows x64 [Java 25](https://docs.aws.amazon.com/corretto/latest/corretto-25-ug/downloads-list.html), official [Severed Chains 3.0.0 (Windows x64)](https://github.com/Legend-of-Dragoon-Modding/Severed-Chains/releases/tag/release-3.0.0), and your NTSC-U game discs or `files` folder.*

> **Note on Player versions for Companion HD mode:** Companion `v0.3.2-beta` was built and qualified with Player `v0.1.2-beta` and passed file/launch checks with [`v0.1.3-beta`](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.3-beta). It has **not** yet been tested with `Player v0.1.5-beta` (Studio `v0.3.3` will align with the latest Player). Without a Player configured, the Companion runs in Native mode.

1. Extract `LOD-Character-Studio-v0.3.2-beta-companion-win64.zip` into its own folder and double-click **`Setup.cmd`**. It installs side by side into `%LOCALAPPDATA%\LOD HD Studio Companion 0.3.2` without modifying your Player.
2. **Manage replacements:** Studio auto-detects a Companion installed in its default folder. Use **File → Character Replacements** to enable, disable, or restore built-in models anytime.
3. **Connect Live Game:** Start **`Live Game.cmd`** in the Companion folder, open Studio's **Live Game** tab, and click **Connect** (Studio discovers a single running game automatically).

---

## Guides, Source & Legal Notice

- **Guides:** [Studio First Steps](https://github.com/daemon2007/LOD-HD-Documentation/blob/main/STUDIO_FIRST_STEPS.md) · [Live Game Guide](https://github.com/daemon2007/LOD-HD-Documentation/blob/main/LIVE_GAME.md) · [Known Limitations](https://github.com/daemon2007/LOD-HD-Documentation/blob/main/KNOWN_LIMITATIONS.md) · [Full `v0.3.2-beta` Release Notes](https://github.com/daemon2007/LOD-Studio/releases/tag/v0.3.2-beta)
- **Developers:** [Build from Source](BUILD.md) · [Companion Engine Source](https://github.com/daemon2007/LOD-HD-Player/tree/studio-v0.3.2-beta-live-engine) · [License](LICENSE) · [Credits](CREDITS) · [Third-Party Notices](THIRD_PARTY.md)

*This independent fan project uses AI-assisted development and generated replacement artwork. It is unaffiliated with Sony, the original developers, and the Severed Chains team. No original PS1 game data is included. Keep local retail references and exports private.*
