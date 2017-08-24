The manager is the flexible component for managing other components. It allows to to define a class in the `$modules` array with or without a fully-qualified namespace. All instances are created via the Dice container to enable maximum flexibility.

The manager also allows the modules it manages to be filtered using a dynamic filter name. The filter is the following: `{$slug}_{$component}_{$class}_modules`

* slug: The safe slug for get_safe_slug
* component: The name of the immediate parent namespace. for `\ComposePress\Starter\Example\ExampleModule`, this would be `Example`.
* class: The class name of the manager class.

So to filter `\ComposePress\Starter\Example\Manager::$modules` you would hook `composepress_starter_example_manager_modules`

The manager also has a `get_modules` and `get_module`. `get_module` can be either the class name or fully qualified name.

The modules array also turns into an associative array after processing with the original value the key, `ExampleModule`, and the instance of the class the value like ``\ComposePress\Starter\Example\ExampleModule``.