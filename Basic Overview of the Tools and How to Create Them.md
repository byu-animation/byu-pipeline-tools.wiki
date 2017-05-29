## Basic Overview of the Tools and How to Create Them
### Maya
All of the Maya tools are located in maya-tools/. When project_maya.sh launches Maya, Maya will look in the maya-tools/shelf/shelf.json for how to make the Maya shelf for the BYU tools.

To add a tool to Maya:

1. Add an icon in the shelf/icons directory. It will need to be a 33x33 .xpm icon file.
    * The light-gray for the icon image is 0x969696
    * The dark gray for the icon background is 0x343434
1. Add a python script into the shelf/scripts directory.
	* Follow the examples of other scripts. The inspire_quote.py demonstrates a fairly simple script that can be used as a starting point.
	* The most important thing is that you have a go() function. This is what the shelf tool in Maya will call when the user pressed the button.
1. Follow the pattern in shelf.json to add another button to the shelf. Make sure to add the path to your icon and script into the new button.
Most unfortunately Maya needs to be restarted every time you change your script. So have fun with that!
### Houdini
For Houdini the shelf is make by houdini-tools/toolbar/byu_tools.shelf.
Each tool has it's own shelf folder in that directory.

To add a tool to Houdini:

1. Write a python script for your tool and save it in houdini-tools/
1. Make your_tool.shelf file following the examples of the other .shelf files. This file should reference the script you made.
1. Add ``<memberTool name="your_tool"/>`` to byu_tools.shelf.
### Mari
Mari doesn't have any tools made for it yet. You will have the unique opportunity of learning how to make tools for it from scratch. Since they Mary and Nuke are both made by The Foundry I would imagine the process would be fairly similar to each other, so you could use the Nuke tools as a guide.
### Nuke
Nuke will use nuke-tools/menu.py to generate the menu for the BYU-tools.

To add a tool to Nuke:

1. Make a 33x33 .xpm icon and add it to nuke-tools/icons/
1. Make a python script and add it to nuke-tools/scripts/
1. In menu.py add ``m.addCommand("Your Tool", 'yourScript.go()', icon="yourIcon.xpm")``
### Project Browser
The Project Browser give a way to easily create and manage all of the assets. Here you can make assignments and set due dates.
