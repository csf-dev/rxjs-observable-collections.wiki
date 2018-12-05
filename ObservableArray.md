The observable implementation of Array is named **ObservableArray**.  This is a subclass of the built-in **Array** type.

## Construction
[Normal array objects] may be created via the `Array` constructor with either:

* Zero or more items indicating the initial contents of the array
* A number indicating the array's initial size

The syntax of an observable array *differs as follows*:

```js
new ObservableArray(sourceArray)
```

The **sourceArray** parameter is optional but if it is provided *it must itself be an array*.  Multiple items passed directly to the constructor is not supported, nor is creating an observable array from just a numeric length.  When the **sourceArray** parameter is provided, its contents are shallow-copied into the created observable array.  Subsequent changes to the source array do not affect the observable array.

To create an observable array from a series of items, consider using `ObservableArray.fromValues()`, described below.

[Normal array objects]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#Syntax

## Properties
All of the properties supported by an ES2015 array are supported by an observable array and have the same values.  In addition, like all observable collections, the observable array exposes an `actions` property.  This emits [a stream of observable actions] as the array is mutated.

[a stream of observable actions]: ObservableActions

## Functions
All of the functions which are supported by an ES2015 array are supported by an observable array and have the same functionality.

In addition to their normal functionality, each of the following functions will emit [an observable action] from the `actions` property of the observable array.

* `copyWithin`
* `fill`
* `pop`
* `push`
* `reverse`
* `shift`
* `sort`
* `splice`
* `unshift`

The following additional functions are available:

### ObservableArray.fromValues()
```js
// Usage
var arr = ObservableArray.fromValues(item1, item2, ... itemN);
```

Use this static function to create an observable array from a series of items passed as [rest parameters].

[rest parameters]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters

### ObservableArray.prototype.replaceContents()
```js
// Usage
arr.replaceContents(newContents);
```

The **newContents** parameter must be an array.  The observable array is first cleared/emptied of all items, and then re-filled using a shallow copy of the new contents parameter.  Then, [an observable action] is emitted from the `actions` property.

### ObservableArray.prototype.setItem()
```js
// Usage
arr.setItem(index, item);
```

The **index** parameter must be a valid array index (a non-negative number).  The **item** is an item to be stored at that index.  Otherwise, this function is equivalent to setting an array item by index such as `arr[index] = item`.  Additionally though, after the item has been set [an observable action] is emitted from the `actions` property.

*Use this function to work around [the limitation described here].*

### ObservableArray.prototype.resize()
```js
// Usage
arr.resize(newLength);
```

The **newLength** parameter must be a valid array length (a non-negative number).  This function is equivalent to resizing an array by setting its `length` property to a new length.  Additionally though, after the array has been resized [an observable action] is emitted from the `actions` property.

*Use this function to work around [the limitation described here].*

[an observable action]: ObservableActions
[the limitation described here]: https://github.com/csf-dev/rxjs-observable-collections/issues/4

