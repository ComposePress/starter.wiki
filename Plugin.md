The plugin class, `Plugin` is your main class file. is is what is returned by your singleton function (child class of `Plugin`)


This class has the following constants:

### PLUGIN_VERSION

This ideally should be the semver version of your plugin 

### PLUGIN_SLUG

This would be the original, dash version of your plugin name, and what is the name of the entry script to your plugin, minus extension

The class has the following methods:

### activate

This is ran on plugin activation

### deactivate

This is ran on plugin deactivation

### uninstall

This is ran on plugin deletion

### get_plugin_file

This getter returns the path to the plugin entry file. Also accessible as `plugin_file` magic property

### get_container

This holds a reference to dice for convenience. Also accessible as `container` magic property

### get_dependencies_exist

This should be overridden and return true or false depending if all dependencies exist to run. If it returns false, `setup_components` is not ran, and the plugin becomes a dummy.

### get_version

This is a getter that returns the `VERSION` constant via late-static calling. Also accessible as `version` magic property

### get_safe_slug

This is a getter than returns a code friendly version of the plugin slug, replacing dashes with underscores

### get_plugin_info

This method can either return all plugin info via `get_plugin_data` or just 1 field

### get_asset_url

This method can take an absolute path or a path relative to the plugin folder. it will use WP `plugin_url` and can be used for asset enqueues as well as other purposes.