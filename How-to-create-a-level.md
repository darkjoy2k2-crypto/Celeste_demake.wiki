1. Requirements:
- LTDK level editor
- a graphic editor. I giveadvice for photoshop here, but you can use any editor that is able to do the same steps.
- Code-editor or at least a Text-editor that recognizes c. I use Visual Studio Code and Notepad++.
- a ready to use python enviroment. Google it; download and install it and set enviroment values properly.

2. Designing a level
Install and get used to Ltdk and do the tutorials to get a better ubderstanduf what you do.

Open the 1-bit project in the ltdk folder from the celeste-demake repository.

First, go to saving options and make szre, simolified is checked in the export features.

Create or edit a level in world mode and name it.
!!! Dimension in x MUST be at least 32 tiles and more important 》》 power of 2 《《. Keep the modulo for later: 32 tiles is 5. 64 means 6. 128 is seven. For success dont go bigger.

Dimension in y should be at least 32 to fill a screen later. I did levels with maximum of 96 yet successfully. Dont blow it.

Switch to layers mode. Draw walls and grids and spikes. Spikes must have exactly one stone tile attached to determinate its direction.

Save the project when you are done.

3. Fit the graphics for Sega Genesis

Open 1bit \simplifief\your_leven_name\simplified\_composite.png in your graphics editor. Further instructions go for Photoshop.

Set color to 255, 0, 255 (pink). Select the flood fill (g). Set tolerance to 1 and neighbour off. Flood-fill the transparent aeea.
Then Image 》mode 》 indexed.
Set mode to adaptive. Max colors 16. Dithering off. No transparency.
Force palette 》load level_palette.ac1 from repository (ltdk-folder). Click ok.
Go to image 》mode 》Color-table. Set the pink color to black. Select the pipette and then the first color to make it transparent. Save the umage to repository-folder in src/res/levels/

3. Rebuild the project
Open the celeste codespace in visual studio.
Navigate to src/res/leves.res
Copy 2 lines from losding a level and change the variable names to a unique name. Change the png name to the one corresponding your saved png.

Rebuild the project for the first time to make intellisense recognize your variable name. Either Strg-Shift-b or write "tasks clean" and "tasks build" in the terminal in the top area.

Copy intgrid.csv from ltdk/1bit/simplified/xour_level to py/transform
Execute the transformscript by typing tasks transform in the terminal. Go to py/transform/your_level.c
Chane the name of the variable fitting your needs and copy ghe whole definition.

4. Adjust level.c
Open src/level.c.
Paste the copief level-definition to the existing top level-definitions. Take care to use a unique and recognizable name.
Get used how the existing levels are defined as example. 
You nedd to create an uniqur area-const, a pickup-const, a platform-const. Locations are set in tile-coordinates (x*8). 

Extend the last levels-const. Copy it, set the names of your unique area, pickup and platform-const. If you dont have pickups or platforms, use platforms-dummy etc and set count to 0.

4. Testing.
Rebuid the project and run the rom.
In title press B & C & START to activate level-select. Select the last level and try.