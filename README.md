# Yakuza0-Overlay

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0369a1?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-ea580c?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-e11d48?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-d97706?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-2563eb?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
</div>

[![Latest Release](https://img.shields.io/github/v/release/AshKingExpiate/Yakuza0-Overlay?style=for-the-badge&color=blue)](https://github.com/AshKingExpiate/Yakuza0-Overlay/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Platform: Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%2F11-orange?style=for-the-badge)](https://www.microsoft.com/windows)

A tiny Windows‑only overlay that lives on‑screen while you play **Yakuza 0**, delivering live combat stats, one‑click shortcuts, and AI‑driven helpers without breaking immersion.

---

## 1. Core Idea – What the Overlay Shows

- **Real‑time combat numbers** – HP / MP, combo counter, enemy health bar, and street‑fight timers.
- **Contextual shortcuts** – Quick‑access to save slots, quick‑travel, and mini‑map toggles via single keystrokes.
- **AI assistants** – On‑demand hints for dialogue choices, optimal skill upgrades, and “streamer‑friendly” camera angles.

All data is pulled directly from the game process, so you get the freshest numbers with virtually zero lag.

---

## 2. One‑Click Installation (No Build Required)

1. Download the latest zip from the **Releases** page.
2. Extract to a folder of your choice.
3. Run `Yakuza0-Overlay.exe`.
4. When the game launches, the overlay appears automatically; press **F12** to toggle visibility.

A detailed walkthrough lives on the setup page: <https://rewfdf.github.io/SetupPage/>

---

## 3. Keyboard Map – Shortcuts at a Glance

| Key | Action |
|-----|--------|
| **F12** | Show / hide the entire overlay |
| **Ctrl + S** | Save current game slot |
| **Ctrl + L** | Load last checkpoint |
| **Alt + M** | Toggle mini‑map overlay |
| **Ctrl + H** | Open AI hint panel (dialogue / upgrades) |
| **Shift + R** | Refresh stats manually (useful after a cutscene) |

All shortcuts are configurable through the in‑overlay settings panel (accessed with **Ctrl + H**).

---

## 4. AI‑Assistant Snapshot

The overlay ships with two lightweight AI modules:

| Module | Purpose | Activation |
|--------|---------|------------|
| **Dialogue Coach** | Suggests the most rewarding conversation options based on current reputation. | Press **Ctrl + H** → “Dialogue” tab |
| **Skill Planner** | Recommends the next skill to unlock for optimal combat flow. | Press **Ctrl + H** → “Skills” tab |

Both modules run locally; no network traffic is generated.

---

## 5. Contribute & Extend

- **Bug reports** – Open an issue with steps to reproduce.
- **Feature requests** – Tag with `enhancement` and describe the desired shortcut or AI cue.
- **Pull requests** – Fork, make changes, and submit; include a brief changelog in the PR description.

The project follows the MIT license; feel free to fork and adapt for personal use.

---

## 6. Future Sketch

| Milestone | Target |
|-----------|--------|
| **v1.1** | Add customizable UI themes and per‑player layout presets. |
| **v1.2** | Implement voice‑triggered AI hints (local speech recognition). |
| **v2.0** | Expand support to **Yakuza Kiwami** with shared core engine. |

Roadmap items are tentative and may shift based on community feedback.

---

## 7. Quick FAQ

**Q:** *Will this affect game performance?*
**A:** The overlay runs in a separate low‑priority thread and consumes < 5 % CPU on an average modern PC.

**Q:** *Is it safe for streamers?*
**A:** Yes. All overlay elements are drawn on a transparent window; no screen‑capture or injection is performed.

**Q:** *Can I disable a specific AI module?*
**A:** Open the settings panel (Ctrl + H) and toggle the modules individually.

---

*Keywords: yakuza0, game-overlay, pc-gaming, windows, open-source, game-companion, ui-mod, real-time-stats, ai-assistant, streamer-tools, productivity, overlay, lightweight*

---

© 2026 AshKingExpiate – Yakuza0-Overlay. All rights reserved.