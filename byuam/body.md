# Body
A [project](project) is made up of various bodies. The pipeline handles three different types of bodies: Assets, Tools, and Shots.

A body is made up of different [elements](element).

With the body class you will have access to important things like the name of the body, where it is stores, and all of it's elements.

The body class also allows you to access the information stored in the [.body file](Project-File-Structure) for each body.

## Nested Classes
* Asset
* Tool
* Shot

## Static Methods
* create_new_dict(name)
* default_departments()
* get_parent_dir()

## Instance Methods
* get_name(self)
* is_shot(self)
* is_asset(self)
* is_tool(self)
* get_description(self, department, name=Element.DEFAULT_NAME)
* get_element(self, department, name=Element.DEFAULT_NAME)
* create_element(self, department, name)
* list_elements(self, department)
* add_reference(self, reference)
* remove_reference(self, reference)
* update_description(self, description)
* get_references(self)
* has_relation(self, attribute, relate, value)

## Assets
Each Asset has an Asset type which is either prop, accessory, set, or character. The type can be used to allow the asset to behave differently. For example you might have a filter to find all character rigs; you could take advantage of the fact that accessories don't have rigs while props might; or in Houdini you might assemble sets differently than you would assemble other assets. As of August 2017 we don't take advantage of this feature very much. You can make more stuff with it.

As a general rule characters are creatures and people, props are the things they interact with and therefore need to be rigged/animated, accessories are all other items, and sets are collections of props and accessories.

Assets elements: models, rigs, textures, designs, materials, and assemblies.

A common misconception is that an asset is the same as a model, however the appropriate relationship is to say that an asset has a model, so be careful how you throw those terms around.

### Instance Methods
* get_type(self)
* update_type(self, new_type)

## Tools
Tools refer to the Houdini digital assets (HDAs) that have been developed specifically for the film.
Tool elements: HDAs.

## Shots
Shot elements: animations, character effects, compositions, effects, layouts, lighting, and renders.

### Instance Methods
* get_frame_range(self)
* update_frame_range(self, new_type)
