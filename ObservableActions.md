Action objects are emitted by the `actions` property which is available from all of the observable collection types in this module.  Action objects describe either the initial state of a collection, or a change which has been applied to the collection's state.

Each collection type has a base class for any actions it may emit. For example, `ObservableArray` uses `ArrayAction`, `ObservableSet` uses `SetAction` and so on.  That base class is never emitted directly though, in favour of a specific subclass based upon the precise action which occurred.  Documentation links for each individual collection's action types follow, the [weak collection wrappers] use the same action classes as their weak counterparts.

* [Array actions](ArrayAction)
* [Set actions](SetAction)
* [Map actions](MapAction)
* [WeakSet actions](WeakSetAction)
* [WeakMap actions](WeakMapAction)

[weak collection wrappers]: WeakCollectionWrappers

## Common to all action objects
All action objects share two properties in common; these are **the action type property** indicating which type of action it represents and also **the collection property** which exposes the collection itself to subscribers.

### The action type
Every action object has a string property named `type` which indicates what action has occurred to the collection.  The possible action types *largely depend upon the collection type*; refer to the collection-type-specific documentation linked above.  Three action types are common to all-or-most collections though.

Action type value   | Meaning
:---------------:   | -------
**initialState**    | Represents the creation/initialization of the collection with zero or more initial values.  *Common to all collection types*.
**replaceContents** | Occurs when the contents of a collection are replaced with entirely new values. *Not applicable to 'weak' collections unless [the wrapper class] is used.*
**clear**           | Occurs when the contents of a collection are cleared. *Not applicable to arrays or to 'weak' collections unless [the wrapper class] is used.*

The `type` property *can be used as a discriminator between possible actions*.  Developers may also accomplish this via the `instanceof` keyword.  The two following lines of code will accomplish the same thing; use whichever technique you prefer.

```js
if(anAction.type === 'push')            { /* It's a push! */ }`
if(anAction instanceof ArrayPushAction) { /* It's a push! */ }`
```

[the wrapper class]: WeakCollectionWrappers

## The collection property
The collection property allows subscribers to read the collection itself.  The property name depends upon the underlying collection type; the name will be one of `array`, `map` or `set`.

*Beware that modifying the collection* from a subscriber to that same collection can be dangerous.  It could lead to an unwanted loop, perhaps even an infinite one.

> Imagine a naïve subscription to an observable array with the intention that any change triggers a sort on that array.  An item is pushed to the array, which triggers an action, which sorts it, which triggers an action, which sorts it again, which triggers an action ...