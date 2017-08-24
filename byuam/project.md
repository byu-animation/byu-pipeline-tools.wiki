# Project

The Project is your access point to all of the bodies in the pipeline.

To get the a project ready to go just do this:

```Python
from byuam import Project

project = Project()
```

After that you can get all sorts of fun things

```Python
shot = project.get_shot('a01')
asset = project.get_asset('grendel')
username = project.get_current_username()
```

The project class also has an [environment object](environment) as part of it's definition. This environment object allows you to access the information stored in the [.project file](Project-File-Structure) for the project.

## Instance Methods
* \__init__(self)
* get_name(self)
* get_project_dir(self)
* get_assets_dir(self)
* get_tools_dir(self)
* get_shots_dir(self)
* get_users_dir(self)
* get_user(self, username=None)
* get_current_username(self)
* get_asset(self, name)
* get_shot(self, name)
* get_tool(self, name)
* get_body(self, name)
* \_create_body(self, name, bodyobj)
* create_asset(self, name, asset_type=AssetType.ACCESSORY)
* create_shot(self, name)
* create_tool(self, name)
* \_list_bodies_in_dir(self, filepath, filter=None)
* list_assets(self, filter=None)
* list_shots(self, filter=None)
* list_tools(self)
* list_sets(self)
* list_bodies(self)
* list_users(self)
* is_checkout_dir(self, path)
* get_checkout(self, path)
* get_checkout_element(self, path)
* delete_shot(self, shot)
* delete_asset(self, asset)
