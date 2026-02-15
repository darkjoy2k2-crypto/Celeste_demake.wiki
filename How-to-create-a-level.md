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

---

## 🎨 3. Graphics & Palette (Sega Genesis)
The Genesis requires indexed 4-bit graphics (16 colors).

1. **Open:** `ltdk/1bit/simplified/[Your_Level]/_composite.png`.
2. **Transparency:** Fill all empty/transparent space with **Pink (255, 0, 255)**.
3. **Convert to Indexed:**
    * **Mode:** Indexed Color (16 colors, Adaptive, No Dither).
    * **Load Palette:** Select `level_palette.act` from the `ltdk` folder.
4. **Fix Index 0:** Go to **Image > Mode > Color Table**. Ensure the first color (Index 0) is the background/transparent color.
5. **Save:** Place the finished PNG in `src/res/levels/`.

---

## 💻 4. Code Integration

### A. Resource Link (`src/res/levels.res`)
Add your level image to the resource file:
```c
IMAGE my_level_gfx "levels/my_level.png" BEST
