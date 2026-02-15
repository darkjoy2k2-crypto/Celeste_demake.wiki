

The Sega Genesis requires a specific indexed color format. instructioare tailored for **Adobe Photoshop**, but can be adapted for any editor that supports indexed palettes.

### 🖼️ File Preparation
1. **Locate Source:** Open `ltdk\1bit\simplified\[your_level_name]\simplified\_composite.png`.
2. **Handle Transparency:**
    * Set your foreground color to **Pink** (R: 255, G: 0, B: 255).
    * Select the **Flood Fill Tool (G)**.
    * Set **Tolerance to 1** and turn **Contiguous (Neighbor) OFF**.
    * Fill the transparent areas with Pink.

### 🌈 Indexing the Palette
1. Go to **Image 》 Mode 》 Indexed Color**.
2. **Palette:** Set to **Local (Adaptive)**.
3. **Colors:** Set to **16**.
4. **Dithering:** Set to **None**.
5. **Transparency:** Uncheck.
6. **Force Palette:** Choose **Custom/Load** and select `level_palette.act` from the `ltdk` folder in the repository. Click OK.

### 🛠️ Final Color Table Adjustment
1. Go to **Image 》 Mode 》 Color Table**.
2. Locate the **Pink** color. Change it to **Black** (0,0,0).
3. Select the **Pipette (Eyedropper)** and click the first color slot in the table to set it as the transparency index.
4. **Export:** Save the image into the repository folder: `src/res/levels/`.

---
**Next Step:** [[4-Rebuild-the-Project]]
