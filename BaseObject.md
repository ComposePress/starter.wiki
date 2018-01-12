The `BaseObject` is the low-level class enabling magic method data access. It allows accessing globals and private properties with getters as a normal instance property.

You can fetch a property if:

* It has a public getter
* The global exists, but its emptiness is not checked

You can set a property if:

* It has a public setter
* If the global already exists. You can not make new globals via magic methods nor should you ever do this unless its a last resort.