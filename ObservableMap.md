The observable implementation of Map is named **ObservableMap**.  This is a subclass of the built-in **Map** type.

## Construction
The syntax of the ObservableMap constructor accepts the same parameters as the base implementation.

```js
new ObservableMap(source)
```

The **source** parameter is optional but if it is provided *it must be an iterable* collection of key/value tuples.  When the **source** parameter is provided it is iterated and its contents shallow-copied into the created observable set.  Subsequent changes to the source object do not affect the observable set.

Key/value tuples are essentially length-two arrays where the first item is the key and the second the value.

### Example
```js
const map = new ObservableMap([
  [ 'key1', 'value1' ],
  [ 'key2', 'value2' ]
]);
```

## Properties
All of the properties supported by an ES2015 map are supported by an observable map and have the same values.  In addition, like all observable collections, the observable map exposes an `actions` property.  This emits [a stream of observable actions] as the map is mutated.

[a stream of observable actions]: ObservableActions

## Functions
All of the functions which are supported by an ES2015 map are supported by an observable map and have the same baseline functionality. In addition, each of the following functions will emit [an observable action] from the `actions` property of the observable map.

* `set`
* `delete`
    * Note - if `delete` is used and the key to be deleted does not exist in the map, *no observable action will be emitted*, since the map was not actually changed.
* `clear`

The following additional function is available:

### ObservableMap.prototype.replaceContents()
```js
// Usage
map.replaceContents(newContents);
```

The **newContents** parameter must be an iterable collection of key/value tuples - as described for the constructor.  The observable map is first cleared/emptied of all items, and then re-filled by iterating the new contents parameter and shallow-copying its items to the map.  Then, [an observable action] is emitted from the `actions` property.

[an observable action]: ObservableActions