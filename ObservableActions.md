Action objects are emitted by the `actions` property which is available from all of the observable collection types in this module.  Action objects describe either the initial state of a collection, or a change which has been applied to the collection's state.

Each collection type has a base class for any actions it may emit. For example, `ObservableArray` uses `ArrayAction`, `ObservableSet` uses `SetAction` and so on.  That base class is never emitted directly though, in favour of a specific subclass based upon the precise action which occurred.  Documentation links for each individual collection's action types follow, the [weak collection wrappers] use the same action classes as their weak counterparts.

* [Array actions](#Array-action-types)
* [Set/WeakSet actions](#Set-action-types)
* [Map/WeakMap actions](#Map-action-types)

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
if(anAction.type === 'push')            { /* It's a push! */ }
if(anAction instanceof ArrayPushAction) { /* It's a push! */ }
```

[the wrapper class]: WeakCollectionWrappers

## The collection property
The collection property allows subscribers to read the collection itself.  The property name depends upon the underlying collection type; the name will be one of `array`, `map` or `set`.

*Beware that modifying the collection* from a subscriber to that same collection can be dangerous.  It could lead to an unwanted loop, perhaps even an infinite one.

> Imagine a naïve subscription to an observable array with the intention that any change triggers a sort on that array.  An item is pushed to the array, which triggers an action, which sorts it, which triggers an action, which sorts it again, which triggers an action ...

## Array action types
The following action types are specific to an [observable array](ObservableArray).

### copyWithin
This action type indicates that the Array [`copyWithin` function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/copyWithin) has been used to modify the array.  The action `type` (see above) is 'copyWithin' and an action object of this type exposes three additional properties:

* **target** - a number which corresponds to the `target` parameter of the original copyWithin function
* **start** - a number which corresponds to the `start` parameter of the original copyWithin function
* **end** - an optional number which corresponds to the `end` parameter of the original copyWithin function

### fill
This action type indicates that the Array [`fill` function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/fill) has been used to modify the array.  The action `type` (see above) is 'fill' and an action object of this type exposes three additional properties:

* **value** - an item which corresponds to the `value` parameter of the original fill function
* **start** - an optional number which corresponds to the `start` parameter of the original fill function
* **end** - an optional number which corresponds to the `end` parameter of the original fill function

### pop
This action type indicates that the Array [`pop` function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/pop) has been used to modify the array.  The action `type` (see above) is 'pop'.  Actions of this type have no extra properties above those common to all actions.

### push
This action type indicates that the Array [`push` function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push) has been used to modify the array.  The action `type` (see above) is 'push' and an action object of this type exposes one additional property:

* **elements** - an array of the items corresponding to the `elements` parameter of the original push function
    * Note that 'rest parameters' used with the original push function are combined into a single array for this property

### reverse
This action type indicates that the Array [`reverse` function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reverse) has been used to modify the array.  The action `type` (see above) is 'reverse'.  Actions of this type have no extra properties above those common to all actions.

### shift
This action type indicates that the Array [`shift` function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift) has been used to modify the array.  The action `type` (see above) is 'shift'.  Actions of this type have no extra properties above those common to all actions.

### sort
This action type indicates that the Array [`sort` function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) has been used to modify the array.  The action `type` (see above) is 'sort' and an action object of this type exposes one additional property:

* **compareFunction** - an optional function which corresponds to the `compareFunction` parameter of the original sort function

### splice
This action type indicates that the Array [`splice` function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice) has been used to modify the array.  The action `type` (see above) is 'splice' and an action object of this type exposes three additional properties:

* **start** - a number which corresponds to the `start` parameter of the original splice function
* **deleteCount** - an optional number which corresponds to the `deleteCount` parameter of the original splice function
* **items** - an optional array which corresponds to the `items` parameter of the original splice function
    * Note that 'rest parameters' used with the original splice function are combined into a single array for this property

### unshift
This action type indicates that the Array [`unshift` function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/unshift) has been used to modify the array.  The action `type` (see above) is 'unshift' and an action object of this type exposes one additional property:

* **elements** - an array of the items corresponding to the `elements` parameter of the original unshift function
    * Note that 'rest parameters' used with the original unshift function are combined into a single array for this property

### resize
This action type indicates that the Array has been [resized to a new length](ObservableArray#ObservableArrayprototyperesize).  The action `type` (see above) is 'resize' and an action object of this type exposes one additional property:

* **newLength** - a number which indicates the new length of the array

### setItem
This action type indicates that a single item in the array [has been set by index](ObservableArray#ObservableArrayprototypesetItem).  The action `type` (see above) is 'setItem' and an action object of this type exposes two additional properties:

* **index** - a number which indicates the index at which the item was set
* **value** - an item which was set into the given index


## Set action types
The following action types are specific to [observable sets](ObservableSet), [observable weak sets](ObservableWeakSet) and [the weak set wrapper](WeakCollectionWrappers).

### add
This action type indicates that the Set [`add` function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/add) has been used to modify the set.  The action `type` (see above) is 'add' and an action object of this type exposes one additional property:

* **value** - an item which corresponds to the `value` parameter of the original add function

### delete
This action type indicates that the Set [`delete` function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/delete) has been used to modify the set.  The action `type` (see above) is 'delete' and an action object of this type exposes one additional property:

* **value** - an item which corresponds to the `value` parameter of the original delete function

## Map action types
The following action types are specific to [observable maps](ObservableMap), [observable weak maps](ObservableWeakMap) and [the weak map wrapper](WeakCollectionWrappers).

### set
This action type indicates that the Map [`set` function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/set) has been used to modify the map.  The action `type` (see above) is 'set' and an action object of this type exposes three additional properties:

* **key** - an item which corresponds to the `key` parameter of the original set function
* **value** - an item which corresponds to the `value` parameter of the original set function
* **newKey** - a boolean which is `true` if a new key was created by this action, or `false` if it reused an existing key in the map

### delete
This action type indicates that the Map [`delete` function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/delete) has been used to modify the map.  The action `type` (see above) is 'delete' and an action object of this type exposes one additional property:

* **key** - an item which corresponds to the `key` parameter of the original delete function