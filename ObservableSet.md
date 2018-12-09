The observable implementation of Set is named **ObservableSet**.  This is a subclass of the built-in **Set** type.

## Construction
The syntax of the ObservableSet constructor accepts the same parameters as the base implementation.

```js
new ObservableSet(source)
```

The **source** parameter is optional but if it is provided *it must be an iterable* collection of items.  When the **source** parameter is provided it is iterated and its contents shallow-copied into the created observable set.  Subsequent changes to the source object do not affect the observable set.

## Properties
All of the properties supported by an ES2015 set are supported by an observable set and have the same values.  In addition, like all observable collections, the observable set exposes an `actions` property.  This emits [a stream of observable actions] as the set is mutated.

[a stream of observable actions]: ObservableActions

## Functions
All of the functions which are supported by an ES2015 set are supported by an observable set and have the same baseline functionality. In addition, each of the following functions will emit [an observable action] from the `actions` property of the observable set.

* `add`
    * Note - if `add` is used and the item to be added already exists in the set, *no observable action will be emitted*, since the set was not actually changed.
* `delete`
    * Note - if `delete` is used and the item to be deleted does not exist in the set, *no observable action will be emitted*, since the set was not actually changed.
* `clear`

The following additional function is available:

### ObservableSet.prototype.replaceContents()
```js
// Usage
set.replaceContents(newContents);
```

The **newContents** parameter must be an iterable collection of items.  The observable set is first cleared/emptied of all items, and then re-filled by iterating the new contents parameter and shallow-copying its items to the set.  Then, [an observable action] is emitted from the `actions` property.

[an observable action]: ObservableActions