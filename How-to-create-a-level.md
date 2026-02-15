# 🏔️ Celeste-Demake: Level Creation Guide

This guide covers the technical workflow for adding new levels to the Celeste-Demake for Sega Genesis.

---

## 🛠️ 1. Required Toolchain
* **LDTK Level Editor:** For map geometry and object placement.
* **Graphics Editor:** Photoshop (recommended), GIMP, or Aseprite.
* **Code Editor:** Visual Studio Code or Notepad++.
* **Python 3.x:** Must be installed and added to your System PATH.

---

## 🗺️ 2. Map Design Rules (LDTK)
1. **Open Project:** Load `ltdk/1-bit.ldtk` from the repository.
2. **Export Settings:** Go to **Project Settings** and ensure **"Save as simplified"** is checked.
3. **Dimensions:** * **Width (X):** Must be a **Power of 2** (32, 64, or 128 tiles).
    * **Height (Y):** Minimum 32 tiles; maximum 96 recommended.

| Tile Width | Exponent ($2^n$) |
| :--- | :--- |
| 32 | 5 |
| 64 | 6 |
| 128 | 7 |

> 💡 **Spike Direction:** Attach exactly one stone tile to a spike to determine its orientation.
