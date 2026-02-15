# 🧪 6. Testing

The final step is to verify that your level loads correctly and that the collisions/mechanics function as intended.

### 🏗️ 1. Rebuild the Project
Before running the game, you must compile your changes.
1. Save all open files in **Visual Studio Code**.
2. Open the terminal inside VS Code.
3. Run the build command:
   * Type `tasks build` and press **Enter**.
   * Alternatively, use the shortcut `Ctrl + Shift + B`.
4. Ensure the terminal output shows a successful build with no errors.

### 🎮 2. Running the ROM
1. Open the newly generated `.gen` or `.bin` ROM file in your Sega Genesis emulator (like Fusion or BlastEm).
2. At the **Title Screen**, you must enter the debug combination to access your level:
   * **Hold B & C** then press **START**.

### 🚩 3. Level Selection
1. Once the **Level Select** menu appears, scroll through the list.
2. Your new level should appear at the bottom of the list.
3. Select it and press **Start** to begin testing.

### 🔍 4. Verification Checklist
While playing your level, check for the following:
* **Collisions:** Are the walls solid?
* **Spikes:** Do they kill the player from the correct direction?
* **Dimensions:** Does the camera scroll correctly according to your Power of 2 width?
* **Pickups:** Do your strawberries or dash refills appear where you placed them?

---
**Congratulations!** You have completed the level creation process.
