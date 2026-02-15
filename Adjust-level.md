# 🛠️ 5. Adjust level.c

This stage involves registering your transformed data into the game’s core logic. You will define the physical boundaries and entity locations for your level.

### 📋 1. Paste Level Definition
Open `src/level.c` in your code editor. 
* Scroll to the existing level definitions at the top of the file.
* Paste the entire data array definition you copied from `py/transform/[your_level].c`.
* **Important:** Ensure the variable name is unique and recognizable (e.g., `const u8 level_data_my_new_level[]`).

### 📐 2. Define Unique Constants
You must create three specific constants for your level. Locations are set in **tile-coordinates** (Position * 8 pixels).

1. **Area Constant:** Defines the width, height, and display name.
2. **Pickup Constant:** Defines positions for strawberries or dash refills.
3. **Platform Constant:** Defines moving platform locations.

> 💡 **Tip:** If your level has no pickups or platforms, reference `pickups_dummy` or `platforms_dummy` and set the count to `0`.

### 🔗 3. Extend the Level List
Navigate to the `levels_const` array at the end of `src/level.c`. This array tells the game which levels are available.

* Copy an existing level entry block.
* Replace the names with your unique **Area**, **Pickup**, and **Platform** constants.
* Set the `res_map` variable to match the unique name you created in `src/res/levels.res`.

---
**Next Step:** [[6-Testing]]
