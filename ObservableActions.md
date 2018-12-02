The observable actions emitted by the `actions` subject upon observable collections have a few properties in common. Beyond the common design, each collection type it's capable of raising actions specific to its own functionality.

## Common properties
The action emitted by the `actions` stream is an object and always contains at least two properties.

### The action type
`type` is a string property which indicates how the collection was changed. Most types are specific to their collection type (for example, only arrays have a 'push' type).

A few types are common to most, or all collection types though:

* `initialState`
    * Indicates the creation of the collection, with zero or more items passed his the constructor.
    * This is common to every observable collection.
* `replaceContents`
    * Raised when a `replaceContents` function is used to replace all of the contents of the collection with zero or more replacement items.
    * Not available for 'weak' collections unless using [their clearable wrapper implementations].
* `clear`
    * Indicates that the collection has been emptied.
    * Available for non-weak Map & Set, plus the clearable wrappers for the weak versions.

[their clearable wrapper implementations]: WeakCollectionWrappers.md