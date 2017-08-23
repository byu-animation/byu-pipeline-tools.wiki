# Body
A [project](TODO) is made up of various bodies. The pipeline handles three different types of bodies: Assets, Tools, and Shots.

## Assets
Assets are either props, accessories, sets, or characters. Assets are composed of various [elements](TODO): models, rigs, textures, designs, materials, and assemblies.
A common misconception is that an asset is the same as a model, however the appropriate relationship (at least as the pipeline tools see it) is to say that an asset has a model, it is a subtle difference and you will likely hear people (even those that are very familiar with the difference) slip up with it all the time. So just keep in mind as you read through this documentation and talk to others that an asset could potentially refer to:

something useful or valuable
short for Houdini Digital Asset
a model
Often it is used in place of body, maybe because the asset is the most common type of body. Or perhaps because "creating a body" sounds stranger than "creating an asset."
Tools refer to the Houdini digital assets (HDAs) that have been developed specifically for the film. HDAs can be created to assist in various things while working in Houdini and saving them in the pipeline will allow everybody to have access to these tools. Tools are only composed of one sub element: HDAs.
Shots are...well shots I guess. The elements that make a shot are animations, character effects, compositions, effects, layouts, lighting, and renders.
To better understand how the pipeline works you first should understand the life of these bodies. And to understand the life of a body you need to understand these terms:

*Note: For the sake of clarity we will discuss these terms looking at the specific case of the model element of an asset body. But everything should also apply to other elements and other bodies as well.
