1. Requirements:
- LTDK level editor
- a graphic editor. I giveadvice for photoshop here, but you can use any editor that is able to do the same steps.
- Code-editor or at least a Text-editor that recognizes c. I use Visual Studio Code and Notepad++.

2. Designing a level
Install and get used to Ltdk and do the tutorials to get a better ubderstanduf what you do.

Open the 1-bit project in the ltdk folder from the celeste-demake repository.

First, go to saving options and make szre, simolified is checked in the export features.

Create or edit a level in world mode and name it.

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
Open the celeste