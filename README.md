<div align="center">

# SubSync by Mistervid

**Precision Offline Subtitle Synchronization • 5ms Native Vocal Formant Alignment**

[![Release](https://img.shields.io/github/v/release/OffxSandaru/subsync-releases?style=for-the-badge&color=4F46E5&label=LATEST%20BUILD)](https://github.com/OffxSandaru/subsync-releases/releases/latest)
[![Platform](https://img.shields.io/badge/PLATFORM-WINDOWS%2010%20%2F%2011%20(x64)-0F172A?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/OffxSandaru/subsync-releases/releases/latest)
[![Privacy](https://img.shields.io/badge/PROCESSING-100%25%20OFFLINE-10B981?style=for-the-badge)](https://github.com/OffxSandaru/subsync-releases)
[![Security](https://img.shields.io/badge/AUTH-ED25519%20HARDWARE%20LOCKED-6366F1?style=for-the-badge)](https://github.com/OffxSandaru/subsync-releases)

<br>

### [⬇️ Download SubSync for Windows (64-bit Installer)](https://github.com/OffxSandaru/subsync-releases/releases/latest)

*Zero cloud uploads • No Python installation required • Instant local processing*

</div>

---

## Core Architecture

**SubSync** extracts native vocal formants directly from your video's audio track at **5ms frame precision** and aligns `.srt` subtitle cues mathematically — eliminating manual time-shifting and frame-rate drift (`23.976` ↔ `25.000` fps).

* **5ms Acoustic Vocal Alignment:** Automatically detects speech onset and locks subtitle timing without relying on external servers.
* **FPS Drift Correction:** Repairs subtitles that start in sync but gradually drift out of sync by the end of a movie or episode.
* **TV Series Batch Engine (Pro):** Smart episode matching across entire season folders with multi-audio track selection (`Eng`, `Hin`, `Jpn`, etc.).
* **Zero-Disk Embedded Runtime:** Compiled native C binary with isolated audio runtime and Ed25519 offline cryptographic licensing.

---

## Edition Comparison

| Feature | Free Edition | SubSync Pro |
| :--- | :---: | :---: |
| **Daily Audio Sync Quota** | 3 Syncs / Day | **Unlimited** |
| **Constant Offset Alignment** | Included | **Included** |
| **5ms FPS Drift Correction** | — | **Included** |
| **Multi-Audio Track Selector** | Default Track | **All Tracks** |
| **TV Series Season Batch Sync** | — | **Included** |
| **AI Sinhala Context Localization** | — | **Coming in v2.0** |

---

## Installation & Windows SmartScreen Guide

1. Download **`SubSync.Setup.v1.0.0.exe`** from the [Latest Release](https://github.com/OffxSandaru/subsync-releases/releases/latest) page.
2. Run the installer. If **Windows SmartScreen** displays *"Windows protected your PC"* (standard for newly published independent builds), click <kbd>More info</kbd> → <kbd>Run anyway</kbd>.
3. Launch **SubSync** from your Desktop or Start Menu.

---

## System Requirements

* **OS:** Windows 10 or Windows 11 (64-bit)
* **RAM:** 4 GB minimum (8 GB recommended for large MKV remux streams)
* **Storage:** 250 MB free disk space

---

<div align="center">

**Engineered by Ravindu Sandaruwan • Official Software Division of Mistervid**

</div>
