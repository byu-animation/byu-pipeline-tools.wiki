## Explanation of All the Files
### app-launch-scripts
Here lies all of of the scripts that load in the custom tools and launches the software. Most of them will be discussed in more detail in the basic overview of the tools.
#### project_env.sh
This script sets all of the environment variables that most of the programs need and all of the other scripts call this script. If many programs need something add it here. If just one needs it add it to the appropriate script.
### assets
Any file that is not code that is needed by the general body of the code can be found here. We have icons, images, test geometry and more!
### bin
I don't really know what these do. Except that the create_project script is housed here.
### byuam
This folder holds all the code for asset management. Here you find information about the elements, environment, and project.
### byugui
This folder holds all the common gui elements that our custom tools use.
byugui/assets has some images that data that some of the elements use.
### tools Folders
These folders contain all of the scripts for that are specific to the various software packages in the pipeline. These are discussed in more detail in the Basic Overview of the Tools and How to Create Them section.