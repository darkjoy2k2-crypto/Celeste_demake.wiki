# 🗺️ 2. Designing a Level

### 🏗️ Getting Started
1. **Setup:** Install **LDTK** and complete the basic tutorials. You must understand the interface before attempting a level for this project.
2. **Open Project:** Open the `1-bit` project located in the `ltdk` folder of the **celeste-demake** repository.

### ⚙️ Saving Configuration
Before you begin drawing, you must ensure the export settings are correct:
* Go to **Saving Options**.
* Make sure **"Simplified"** is checked in the **Export Features**. This is required for the transformation scripts to work.

### 📏 Level Dimensions (Hardware Constraints)
Create or edit a level in **World Mode** and name it. You must follow these exact sizing rules for the Sega Genesis:

* **Width (X):** MUST be at least 32 tiles and, more importantly, a **Power of 2**. 
* **Keep the Modulo/Exponent for later:**
    * **32 tiles** = 5
    * **64 tiles** = 6
    * **128 tiles** = 7
* **Restriction:** For success, do not go larger than 128 tiles.

* **Height (Y):** Should be at least **32 tiles** to fill a screen properly. 
* **Restriction:** A maximum of **96 tiles** is recommended. Do not exceed this or the level may fail to load.

### ✍️ Layers and Mechanics
Switch to **Layers Mode** to build your map:
1. **Terrain:** Draw your walls, grids, and platforms.
2. **Spikes:** Spikes must have **exactly one stone tile** attached to them. The engine uses this single stone tile to determine the spike's direction (Up, Down, Left, or Right).

### 💾 Saving
Save the project when you are finished. LDTK will automatically generate the simplified files in the project folder.

---
**Next Step:** [[3-Fitting-Graphics-for-Sega-Genesis]]
