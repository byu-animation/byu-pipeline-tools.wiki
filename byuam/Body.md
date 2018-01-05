# Body
A [project](Project) is made up of various bodies. The pipeline handles three different types of bodies: Assets, Tools, and Shots.

A body is made up of different [elements](Element).

With the body class you will have access to important things like the name of the body, where it is stores, and all of it's elements.

The body class also allows you to access the information stored in the [.body file](Project-File-Structure) for each body.

## Nested Classes
* [AssetType](AssetType)
* [Asset](Asset)
* [Tool](Tool)
* [Shot](Shot)
* [CrowdCycle](CrowdCycle)

## Static Methods
* create_new_dict(name)
* default_departments()
* get_parent_dir()

## Instance Methods
* get_name(self)
* is_shot(self)
* is_asset(self)
* is_tool(self)
* is_crowd_cycle(self)
* get_description(self, department, name=Element.DEFAULT_NAME)
* get_element(self, department, name=Element.DEFAULT_NAME)
* create_element(self, department, name)
* list_elements(self, department)
* add_reference(self, reference)
* remove_reference(self, reference)
* update_description(self, description)
* get_references(self)
* has_relation(self, attribute, relate, value)
