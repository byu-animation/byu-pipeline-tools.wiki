# Registry
Registry class to be used by shot and asset objects when creating element instances.

Each department should define a factory method that will return the proper subclass of element for that department.

<!-- TODO: Some examples of how this works would be good. -->

## Instance Methods
* \__init__(self)
* element_factory(self, filepath)
* maya_element_factory(self, filepath)
* hda_element_factory(self, filepath)
* asset_element_factory(self, filepath)
* shot_element_factory(self, filepath)
* cycle_element_factory(self, filepath)
* create_element(self, department, filepath=None)
