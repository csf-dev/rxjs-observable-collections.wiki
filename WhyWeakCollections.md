Weak collections (`WeakMap` & `WeakSet`) are so-named because they use *weak references* to their keys/items, rather than normal strong references.  Weak collection are *only applicable* when the items in a set or the keys in a map are **objects** and not primitives like strings or numbers.

## Objects use 'reference equality'
Some background first; in JavaScript, two objects are only considered to be equal if they are *both references to the same object*.  Two objects which have identical shape & identical values (even if they are both created from the same prototype)  *are not equal if they are two different objects*.  For example:

```js
const one = { foo: 'bar' };
const two = { foo: 'bar' };
console.log(one == two);
// false
```

## Objects can become 'orphans' in a set or map
Given that two identical objects are not equal, consider this example which uses a `Set` that contains objects.

```js
function getWeather() {
  const weather = new Set();
  if(skyColor == 'gray') {
    const cloudy = { description: 'Cloudy' } };
    weather.add(cloudy);
  }
  return weather;
}

const weather = getWeather();
console.log(weather.has({ description: 'Cloudy' }));
// Always false, even if skyColor was gray
// This is because we have to create a new object to
// test with the has function, which is not equal
// to the original object stored in the set.
```

In fact, outside of the scope of the `if(skyColor == 'gray') {` block, the object `cloudy` is an **orphan**.  The original reference to this object has gone 'out of scope', and the only way to gain a reference to the object again would be to iterate over the keys of the set to retrieve it.  That limits the usefulness/meaning of a set, because the standard `add`, `has` and `delete` functions should not require iterating through the set first to find an item.

The same problem applies to `Map`, where an object is used as a key.

## Risk of memory leaks
The examples above have shown how 'orphaned' objects are useless as items in a set or keys in a map because they cannot be meaningfully accessed once they become orphans.  However, in a normal set/map, those objects are still contained in the collection and still continue to 'use up' memory.  The JavaScript runtime will continue to keep those orphaned objects 'alive'; it will not remove them via garbage collection.

Over a significant period of time, in a 'busy' collection, this can lead to significant memory leaks.  The JavaScript runtime will be maintaining redundant objects in-memory *just because the Set/Map is 'keeping them alive'*.

## Enter WeakSet & WeakMap
The `WeakSet` and `WeakMap` collections work around the memory-leak problem described above.  The way in which the weak collections reference their items/keys is via a weak reference.  The presence of an object as an item/key in the collection does not (on its own) prevent the JavaScript grabage collector from disposing of an object.

As long as objects may be referenced elsewhere (they are not orphans), then they are still useful within a weak set or map.  Once the object becomes an orphan though, a weak set/map won't keep the object alive, and so the memory leak is avoided.

The weak collections present a functional trade-off though.  Weak sets/maps cannot **iterate** through or **clear** their contents.  Where it comes to clearing/replacing contents, the rxjs observable collections module provides a solution in the form of [clearable weak collection wrappers].

[clearable weak collection wrappers]: WeakCollectionWrappers