​1. Prerequisites
​Before beginning, ensure you have the following tools installed and configured:
​LDTK Level Editor: The primary tool for map design.
​Graphics Editor:  Photoshop is recommended, but any editor supporting indexed color palettes (e.g., GIMP or Aseprite) will work.
​Code Editor: Visual Studio Code or Notepad++ (ensure C syntax highlighting is active).
​Python Environment: Python must be installed with "Add to PATH" enabled in your system environment variables.
​2. Designing the Level
​Project Setup: Launch LDTK and open the 1-bit project located in the ltdk folder of the Celeste-Demake repository.
​Export Settings: In the project settings, ensure "Save as simplified" is checked under Export Features.
​Level Dimensions: Create a new level in World Mode.
​Width (X): Must be a power of 2 (e.g., 32, 64, or 128 tiles).
​Note: Remember your power-of-2 exponent for later (32 = 2^5, 64 = 2^6, 128 = 2^7). Do not exceed 128 for stability.
​Height (Y): Minimum 32 tiles to fill the screen; maximum 96 tiles recommended.
​Layering: Switch to Layers Mode to draw your walls, grids, and hazards.
​Spikes: Each spike must have exactly one stone tile attached to it to determine its orientation.
​Save: Save the project to generate the simplified output files.
​3. Formatting Graphics for Sega Genesis
​The Genesis requires a specific indexed color format. Follow these steps in your graphics editor:
​Open Source: Load ltdk/1bit/simplified/[Your_Level_Name]/_composite.png.
​Transparency Prep: * Set your foreground color to Pink (255, 0, 255).
​Use the Flood Fill (G) tool (Tolerance: 1, Contiguous: Off) to fill all transparent areas with pink.
​Indexing:
​Go to Image > Mode > Indexed Color.
​Palette: Local (Adaptive) | Colors: 16 | Dither: None.
​Apply Palette:
​Under the Palette options, select Custom/Load and load level_palette.act from the repository's ltdk folder.
​Final Polish:
​Go to Image > Mode > Color Table.
​Change the Pink slot to Black. Use the eyedropper to ensure the first color index is set for transparency.
​Save the file to src/res/levels/.
​4. Rebuilding the Project
​Resource Linkage: In VS Code, open src/res/levels.res. Copy an existing level entry and update the variable names and file path to match your new PNG.
​Initial Build: Run a build (Ctrl+Shift+B or type tasks build in the terminal) so Intellisense recognizes your new variables.
​Data Transformation:
​Copy intgrid.csv from your LDTK export folder to py/transform.
​Run the command tasks transform in the terminal.
​Open the generated .c file in py/transform/[Your_Level], rename the variable as needed, and copy the entire definition.
​5. Adjusting level.c
​Level Definition: Open src/level.c and paste your copied level definition at the top. Ensure the name is unique.
​Constants: Define your area-const, pickup-const, and platform-const.
​Note: Use tile coordinates (X \times 8).
​If your level has no pickups or platforms, use the platforms-dummy constant and set the count to 0.
​Registration: Scroll to the levels-const array and add your new level, referencing the unique constants you just created.
​6. Testing
​Rebuild the project and launch the ROM.
​At the Title Screen, press B + C + Start to open the Level Select menu.
​Navigate to your level and test the mechanics.
​Would you like me to create a quick reference table for the power-of-2 tile calculations?