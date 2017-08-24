The Component, `ComponentAbstract`, is the building block of ideally all your classes. It extends BaseObject as well for magic methods.

A Component will have a parent and always direct access to the main plugin object. These objects may or may not be the same. Due to this you can have a potential unlimited nesting of components via injection.

 A component is publicly accessible and will be auto-initialized if it follows the following rules:

* Is an instance of `ComponentAbstract`
* Has a getter of get_PROPERTY
* The getter is public

If any of these fail and the plugin tries to access `plugin`/`get_plugin`, an exception may be thrown.

