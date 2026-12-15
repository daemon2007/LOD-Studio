<div align="center">

# 🎨 LOD Character Studio (`v0.3.3-beta`)

**Import custom rigged 3D models for all 9 playable characters (battle & outside battle), edit animations, and preview live in-game.**

[![Download Studio](https://img.shields.io/badge/Download-LOD%20Studio%20v0.3.3--beta-6d28d9?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/daemon2007/LOD-Studio/releases/download/v0.3.3-beta/LOD-Character-Studio-v0.3.3-beta-win64.zip)
[![Watch Showcase](https://img.shields.io/badge/YouTube-LOD%20Studio%20%2B%20HD%20Play-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=Z8pGTjOpOmM)
[![Just Want to Play?](https://img.shields.io/badge/Just%20Play%20HD-LOD%20HD%20Player%20v0.1.5--beta-c81e1e?style=for-the-badge)](https://github.com/daemon2007/LOD-HD-Player/releases/latest)

![Latest Release](https://img.shields.io/github/v/release/daemon2007/LOD-Studio?style=flat-square&color=6d28d9)
![Java Bundled](https://img.shields.io/badge/Java-Bundled%20(No%20Install)-16a34a?style=flat-square)
![All 9 Characters](https://img.shields.io/badge/Import-All%209%20Battle%20%2B%20Field-2563eb?style=flat-square)

</div>

> [!NOTE]
> **Just want to play the HD game?** Download [**LOD HD Player (`v0.1.5-beta`)**](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.5-beta) instead.

---

## 📦 Start with two ZIPs

**[1 · Studio app](https://github.com/daemon2007/LOD-Studio/releases/download/v0.3.3-beta/LOD-Character-Studio-v0.3.3-beta-win64.zip)** (61.9 MiB) &nbsp; + &nbsp; **[2 · Starter Assets](https://github.com/daemon2007/LOD-HD-Assets/releases/download/v0.1.0-beta/M3-4B1_STUDIO_STARTER_ASSETS.zip)** (43.7 MiB)

Have your extracted NTSC-U game `files` folder ready. Studio includes Java and the Interactive Academy. You can add the Companion later for in-game testing.

---

## 🚀 Quick Start (3 Steps)

### Path A: Studio Only (Import, Pose & Interactive Academy)
*Java is bundled — no Player or separate Java installation is required.*

1. **Unzip Studio** into a new, writable folder with a simple path (e.g., `C:\Tools\LOD-Character-Studio` — avoid `Program Files` or non-English characters).
2. **Unzip Starter Assets** (`M3-4B1_STUDIO_STARTER_ASSETS.zip`) into the **same folder** containing `LOD Character Studio.exe`.
3. **Double-click `Launch Studio.cmd`** and select your extracted NTSC-U game `files` folder (`SCUS_944.91`). Press **`F1`** anytime for the built-in Interactive Academy.

> [!TIP]
> **Quick check** — Open the folder containing `LOD Character Studio.exe`. You should see `library` beside it. If the sample rigs are missing, check whether you extracted Starter Assets one folder too deep.

The beta is unsigned. [Checksums and release files](https://github.com/daemon2007/LOD-Studio/releases/tag/v0.3.3-beta) are available for verification.

### Path B: Test Your Custom Characters In-Game (Optional)
*Requires Windows x64 [Java 25](https://docs.aws.amazon.com/corretto/latest/corretto-25-ug/downloads-list.html), official [Severed Chains 3.0.0 (Windows x64)](https://github.com/Legend-of-Dragoon-Modding/Severed-Chains/releases/tag/release-3.0.0), your NTSC-U game discs or `files` folder, and [**LOD HD Player (`v0.1.5-beta`)**](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.5-beta) for HD play.*

1. Unzip `LOD-Character-Studio-v0.3.3-beta-companion-win64.zip` and double-click **`Setup.cmd`**. It auto-detects `%LOCALAPPDATA%\LOD HD Player\runtime` and installs side by side into `%LOCALAPPDATA%\LOD HD Studio Companion 0.3.3` (copying saves/packages from older Companions automatically).
2. In Studio, use **File → Character Replacements** to enable, disable, or restore any character (battle or field).
3. To preview live, start **`Live Game.cmd`**, open Studio's **Live Game** tab, and click **Connect**.

---

## 📦 All downloads

Download from the **[Latest Release (`v0.3.3-beta`)](https://github.com/daemon2007/LOD-Studio/releases/tag/v0.3.3-beta)**:

| File | Size | Do I need it? | What it is |
| --- | ---: | --- | --- |
| [**`LOD-Character-Studio-v0.3.3-beta-win64.zip`**](https://github.com/daemon2007/LOD-Studio/releases/download/v0.3.3-beta/LOD-Character-Studio-v0.3.3-beta-win64.zip) | 61.9 MiB | **Yes (Everyone)** | Main Studio app + bundled Java + Interactive Academy v26.1. |
| [**`M3-4B1_STUDIO_STARTER_ASSETS.zip`**](https://github.com/daemon2007/LOD-HD-Assets/releases/download/v0.1.0-beta/M3-4B1_STUDIO_STARTER_ASSETS.zip) | 43.7 MiB | **Yes (Everyone)** | Starter rigs & samples from [LOD-HD-Assets (`v0.1.0-beta`)](https://github.com/daemon2007/LOD-HD-Assets/releases/tag/v0.1.0-beta). |
| [**`LOD-Character-Studio-v0.3.3-beta-companion-win64.zip`**](https://github.com/daemon2007/LOD-Studio/releases/download/v0.3.3-beta/LOD-Character-Studio-v0.3.3-beta-companion-win64.zip) | 109.7 MiB | **Optional (Play in-game)** | Companion runtime to test your custom 9-character battle & field models and Live Game. |

<details>
<summary><strong>Other Downloads (Standalone Academy, Source Archives &amp; Checksums)</strong></summary>

- `LOD-Character-Studio-v0.3.3-beta-academy-v26.1-learner.zip` (`14.2 MiB`) — Standalone offline Interactive Academy v26.1 (already bundled inside `win64.zip`).
- `LOD-Character-Studio-v0.3.3-beta-studio-source.zip` (`2.4 MiB`) — Studio source.
- `LOD-Character-Studio-v0.3.3-beta-engine-source.zip` (`2.5 MiB`) — Companion Engine source.
- `LOD-Character-Studio-v0.3.3-beta-companion-third-party-source.zip` (`74.6 MiB`) — Corresponding source for bundled companion libraries.
- `LOD-Character-Studio-v0.3.3-beta-SHA256SUMS.txt` — SHA-256 checksums for all release archives.

</details>

---

## 🎬 Watch LOD Studio + HD Play In Action

<div align="center">
  <a href="https://www.youtube.com/watch?v=Z8pGTjOpOmM">
    <img src="https://img.youtube.com/vi/Z8pGTjOpOmM/maxresdefault.jpg" alt="LOD Studio + HD Play (Beta)" width="80%" />
  </a>
  <br />
  <strong><a href="https://www.youtube.com/watch?v=Z8pGTjOpOmM">▶ Watch LOD Studio + HD Play (Beta) on YouTube</a></strong>
</div>

---

## 📖 Guides, Source & Legal Notice

- **Guides:** [Studio First Steps](https://github.com/daemon2007/LOD-HD-Documentation/blob/main/STUDIO_FIRST_STEPS.md) · [Live Game Guide](https://github.com/daemon2007/LOD-HD-Documentation/blob/main/LIVE_GAME.md) · [Known Limitations](https://github.com/daemon2007/LOD-HD-Documentation/blob/main/KNOWN_LIMITATIONS.md) · [Full `v0.3.3-beta` Release Notes](https://github.com/daemon2007/LOD-Studio/releases/tag/v0.3.3-beta)
- **Developers:** [Build from Source](BUILD.md) · [License](LICENSE) · [Credits](CREDITS) · [Third-Party Notices](THIRD_PARTY.md)

*This independent fan project uses AI-assisted development and generated replacement artwork. It is unaffiliated with Sony, the original developers, and the Severed Chains team. No original PS1 game data is included. Keep local retail references and exports private.*
