The `actions` subject upon observable collections emits a stream of **Action** objects. These actions describe how the state of the collection has changed, as well as providing access to the collection itself.

## The action type property
Every action object instance has one property in common - its `type`. This string describes the state change represented by this action. Many of the available actions are *specific to the collection type*, but a few are common to all or most.

Value | Meaning
:---: | -------
**initialState** | Not a state change per-se. Represents the creation of the collection with zero or more initial values.
**replaceContents** | Occurs when the contents of a collection are replaced with entirely new values. *Not applicable to 'weak' collections unless [the clearable wrapper] is used.*
**clear** | Occurs when the contents of a collection are cleared. *Applicable to non-'weak' maps and sets, and [their clearable 'weak' wrappers].*

Other action types are available but they are *specific to the collection type*.

[the clearable wrapper]: WeakCollectionWrappers
[their clearable 'weak' wrappers]: WeakCollectionWrappers

## The collection property
Every action object also provides at least one other property, a reference to the collection itself. This property is named either `array`, `map` or `set` depending on the underlying collection type.

## Further properties are specific to the collection/action
Actions may have further properties depending upon which action the `type` property represents. Generally-speaking, these properties provide access to the parameters with which the collection was modified. For example, when pushing to an array, the 'push action' object exposes the items which were added to the end of the array.

The collection & action-specific properties (along with the additional action types) are documented with the collection which uses them.

* [Array](ObservableArray)
* [Set](ObservableSet)
* [Map](ObservableMap)
* [WeakSet](ObservableWeakSet)
* [WeakMap](ObservableWeakMap)
* [WeakSetWrapper](ObservableWeakSetWrapper)
* [WeakMapWrapper](ObservableWeakMapWrapper)