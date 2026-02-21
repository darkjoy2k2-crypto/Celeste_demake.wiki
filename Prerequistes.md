### 🛠️ 1. Requirements

Before you begin, you must have a functioning development environment. Ensure all the following tools are installed.

---

### 🏗️ Level Editor
* **LDTK (Level Designer Toolkit):** The primary tool for map creation.
    * **Action:** [Download LDTK](https://ldtk.io/)
    * **Note:** It is highly recommended to do the built-in tutorials to understand the layer and grid systems before editing the project.

### 🎨 Graphics Editor
* **Adobe Photoshop:** The industry standard, used for the specific instructions in this wiki.
    * **Action:** [Adobe Photoshop Official](https://www.adobe.com/products/photoshop.html)
* **Alternatives:** You can use any editor capable of handling indexed color palettes and `.act` files (e.g., [GIMP](https://www.gimp.org/) or [Aseprite](https://www.aseprite.org/)).

### 🕹️ SGDK (Sega Genesis Development Kit)
The essential toolchain for compiling C code into Sega Genesis ROMs.
* **Action:** [Download SGDK Latest Release](https://github.com/Stephane-D/SGDK/releases)
* **Setup:**
    1. Extract the folder to a simple path (e.g., `C:\SGDK`).
    2. Add the `bin` folder (e.g., `C:\SGDK\bin`) to your system **PATH** environment variable.
    3. **Verify:** Open a terminal and type `make --version` to ensure it is recognized.

### 💻 Code & Text Editors
You need an editor that recognizes C syntax for editing resource files and level definitions.
* **Visual Studio Code (Recommended):** [Download VS Code](https://code.visualstudio.com/)
    * **SGDK Integration:** Install the **C/C++ extension** and add `C:/SGDK/inc` to your **Include Path** in the C/C++ configurations to enable IntelliSense.
* **Notepad++:** [Download Notepad++](https://notepad-plus-plus.org/)

### 🐍 Python Environment
A ready-to-use Python environment is required to run the `transformscript`.
* **Action:** [Download Python](https://www.python.org/downloads/)
* **CRITICAL:** During installation, you must check the box that says **"Add Python to PATH"**. 
* **Verify:** If you are unsure, search "how to set environment values for Python" to ensure your terminal can execute python commands globally.

---

**Next Step:** [[Fitting-Graphics-for-Sega-Genesis]]