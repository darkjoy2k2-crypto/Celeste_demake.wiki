# ⚙️ 4. Rebuild the Project

Once your graphics and LDTK files are ready, you must link them in the code.

### 🔗 1. Resource Linking
1. Open the Celeste codespace in **Visual Studio Code**.
2. Navigate to `src/res/levels.res`.
3. Copy two lines from an existing level entry.
4. **Rename variables:** Change the variable names to a unique name and update the `.png` path to match the file you saved in Chapter 3.

### 🏗️ 2. Initial Build
You must build the project so **Intellisense** recognizes your new variables:
* Use `Ctrl + Shift + B`.
* **OR** type `tasks clean` and then `tasks build` in the terminal.

### 🔄 3. Transforming Data
1. Copy `intgrid.csv` from `ltdk/1bit/simplified/[your_level]/` to the `py/transform` folder.
2. In the VS Code terminal, type `tasks transform` and hit Enter.
3. Navigate to `py/transform/[your_level].c`.
4. **Rename the variable** inside this file to fit your project needs.
5. **Copy the entire definition** (the array of hex values).

---
**Next Step:** [[5-Adjust-Level-C]]
