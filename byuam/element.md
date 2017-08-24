# Element
Elements do a lot of the heavy lifting. This class does the checkout, publish, assignments, and caching stuff.

## Nested Classes
* [Checkout](checkout)
* AssetElement
* ShotElement

The checkout class is pretty important. When you checkout an element you will get an object that is of type Checkout. I need to do some more research to fully understand this one.
<!-- TODO Figure out what they do and write it here -->

As far as I can tell AssetElement and ShotElement don't really do anything at all. In fact in the element class there is a note that asks if we even need them. But I don't know so I'm just going to leave it there for now.

## Sub-classes
Houdini.py
Maya.py

I'm guessing that since elements save the files all the time that perhaps these sub-classes have the specific information for Houdini or Maya files?
<!-- TODO Figure out what they do and write it here -->

## Static Methods
* create_new_dict(name, department, parent_name):

## Instance Methods
* \__init__(self, filepath=None):
* load_pipeline_file(self, filepath):
* \_update_pipeline_file(self):
* get_name(self):
* get_parent(self):
* get_dir(self):
* get_department(self):
* get_long_name(self):
* get_short_name(self):
* get_status(self):
* get_assigned_user(self):
* get_last_publish(self):
* list_publishes(self):
* get_last_note(self):
* list_notes(self):
* get_start_date(self):
* get_end_date(self):
* get_app_ext(self):
* get_app_filename(self):
* get_app_filepath(self):
* get_version_dir(self, version):
* get_cache_ext(self):
* get_cache_dir(self):
* get_render_dir(self):
* list_checkout_users(self):
* update_status(self, status):
* update_assigned_user(self, username):
* update_start_date(self, date):
* update_end_date(self, date):
* update_checkout_users(self, username):
* update_notes(self, note):
* get_checkout_dir(self, username):
* checkout(self, username):
* publish(self, username, src, comment, status=None):
* update_cache(self, src, reference=False):
* list_cache_files(self):
