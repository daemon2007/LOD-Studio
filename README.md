<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.jpg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.jpg" />
  <img alt="LOD Studio — The Legend of Dragoon Modding Suite" src="assets/hero-dark.jpg" width="100%" />
</picture>

<br /><br />

<a href="https://github.com/daemon2007/LOD-Studio/releases/latest">
  <img src="assets/btn-download-studio.svg" alt="Download v0.3.3-beta" height="40" />
</a>
&nbsp;
<a href="https://github.com/daemon2007/LOD-HD-Player">
  <img src="assets/btn-player.svg" alt="LOD HD Player" height="40" />
</a>
&nbsp;
<a href="https://github.com/daemon2007/LOD-HD-Assets/releases">
  <img src="assets/btn-assets.svg" alt="Starter Assets" height="40" />
</a>
&nbsp;
<a href="https://daemon2007.github.io/LOD-HD-Player/">
  <img src="assets/btn-live-showcase.svg" alt="Interactive Showcase" height="40" />
</a>

<br /><br />

<sub><b>Windows 10/11 x64</b> &nbsp;·&nbsp; Portable Java 25 Bundled &nbsp;·&nbsp; <b>v0.3.3-beta</b> &nbsp;·&nbsp; Aligned with Player <b>v0.1.5-beta</b></sub><br />
<sub>Unofficial, noncommercial community animation &amp; character import suite for <i>The Legend of Dragoon HD Remaster</i>.</sub>

</div>

<br />

## Workspace Preview

<p align="center">
  <img src="assets/studio-workspace.jpg" alt="LOD Studio Workspace Preview" width="100%" />
</p>

---

## Capabilities

<table>
  <tr>
    <td width="33.3%" valign="top">
      <h3>9-Character Import</h3>
      <p>Import custom battle and field models for all 9 playable characters, inspect skin weights with reversible optimization, and stage packages directly into Play HD.</p>
    </td>
    <td width="33.3%" valign="top">
      <h3>Live Game Preview</h3>
      <p>Edit field and battle animations, test adjustments live inside the companion runtime, and export portable <code>.animcorr.json</code> fixes anyone can drop into <code>state/corrections</code>.</p>
    </td>
    <td width="33.3%" valign="top">
      <h3>Interactive Academy v26.1</h3>
      <p>Bundled offline learning track with guided exercises and the Live Game contributor companion — press <b>F1</b> anytime inside Studio to launch.</p>
    </td>
  </tr>
</table>

---

## Quick Start

1. **Download Studio:** Get [`LOD-Character-Studio-v0.3.3-beta-win64.zip`](https://github.com/daemon2007/LOD-Studio/releases/download/v0.3.3-beta/LOD-Character-Studio-v0.3.3-beta-win64.zip) (61.9 MiB) from [Releases](https://github.com/daemon2007/LOD-Studio/releases/latest) and extract into a writable folder.
2. **Add Starter Assets:** Download **Kongol Starter Assets** from [LOD-HD-Assets Releases](https://github.com/daemon2007/LOD-HD-Assets/releases) and extract into the same folder as the Studio executable.
3. **Launch &amp; Learn:** Run **LOD Studio** and press **F1** (or **Help → Open the full user manual**) to start **Interactive Academy v26.1**.
4. **Live Preview (Optional):** Download the matching [`LOD-Character-Studio-v0.3.3-beta-companion-win64.zip`](https://github.com/daemon2007/LOD-Studio/releases/download/v0.3.3-beta/LOD-Character-Studio-v0.3.3-beta-companion-win64.zip) companion runtime (requires Player [`v0.1.5-beta`](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.5-beta) HD assets).

<details>
<summary><b>Full 9-Character Authoring &amp; Prepared Battle Timelines</b></summary>
<br />

To edit all 9 characters and all 35 normal Additions:
1. Extract **Authoring Assets Part 1 &amp; 2** from [LOD-HD-Assets Releases](https://github.com/daemon2007/LOD-HD-Assets/releases) into your Studio root (the `library/` folders merge cleanly; keep personal edits under `state/`).
2. Generate prepared battle timelines locally from your own NTSC-U retail data following the [Battle Clip Library Policy](https://github.com/daemon2007/LOD-HD-Assets/blob/main/BATTLE_CLIP_LIBRARY_POLICY.md).

</details>

<details>
<summary><b>Release Checksums (v0.3.3-beta)</b></summary>
<br />

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `LOD-Character-Studio-v0.3.3-beta-win64.zip` | 64,903,833 | `a2891fe935925442aff0910d72a583f022498d078e6929b70b9e8517f7899cc6` |
| `LOD-Character-Studio-v0.3.3-beta-companion-win64.zip` | 115,022,891 | `d1546b3b80acc568c38695fc055996607d2de7cea768564e4e816d3e86db4967` |
| `LOD-Character-Studio-v0.3.3-beta-academy-v26.1-learner.zip` | 14,937,451 | `17149ead4341a0bb1c3b1d5cee4110244483e4bde3fc05eeb22d483786d2ca05` |
| `LOD-Character-Studio-v0.3.3-beta-studio-source.zip` | 2,492,822 | `5e67c14657c6f0e3f3cc74a01052a7f7ecfc4d1be9af9e732c334b73887b832d` |
| `LOD-Character-Studio-v0.3.3-beta-engine-source.zip` | 2,653,103 | `94bdac94cc6504c04234592e732fb9bfc8d07f692787d1fc3fb677dd5f94384d` |

</details>

---

## Project Ecosystem

| Repository | Purpose | Latest |
| --- | --- | --- |
| **[LOD-HD-Player](https://github.com/daemon2007/LOD-HD-Player)** | Modified Severed Chains engine, Windows Player installer &amp; updater | [`v0.1.5-beta`](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.5-beta) |
| **[LOD-Studio](https://github.com/daemon2007/LOD-Studio)** | Character importer, live animation editor &amp; Interactive Academy v26.1 | [`v0.3.3-beta`](https://github.com/daemon2007/LOD-Studio/releases/tag/v0.3.3-beta) |
| **[LOD-HD-Assets](https://github.com/daemon2007/LOD-HD-Assets)** | Starter packs, 9-character authoring rigs, weapons &amp; clip policy | [Releases](https://github.com/daemon2007/LOD-HD-Assets/releases) |
| **[LOD-HD-Documentation](https://github.com/daemon2007/LOD-HD-Documentation)** | Install guides, Academy onboarding, known limitations &amp; contributing | [Handbook](https://github.com/daemon2007/LOD-HD-Documentation) |

<p align="center">
  <sub>
    <a href="https://github.com/daemon2007/LOD-HD-Documentation/blob/main/STUDIO_FIRST_STEPS.md">Studio First Steps</a> &nbsp;·&nbsp;
    <a href="https://github.com/daemon2007/LOD-HD-Documentation/blob/main/ACADEMY_PRACTICE.md">Academy Practice</a> &nbsp;·&nbsp;
    <a href="BUILD.md">Build from Source</a> &nbsp;·&nbsp;
    <a href="LICENSE">License</a> &nbsp;·&nbsp;
    <a href="CREDITS">Credits</a> &nbsp;·&nbsp;
    <a href="THIRD_PARTY.md">Third-Party Notices</a>
  </sub>
</p>
