# Environment
The Environment class will give you things relating to the file structure.

## Static Methods
* create_new_dict(name, assets_dir, shots_dir, tools_dir, users_dir, hda_dir, email_address=None, email_password=None):

## Instance Methods
* \__init__(self)
* get_project_name(self)
* get_project_dir(self)
* get_assets_dir(self)
* get_shots_dir(self)
* get_tools_dir(self)
* get_hda_dir(self)
* \_create_user(self, username)
* get_user(self, username=None)
* get_users_dir(self)
* get_current_username(self)
* get_user_workspace(self, username=None)
* sendmail(self, dst_addresses, subject, message)
