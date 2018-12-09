Weak collections (`WeakMap` & `WeakSet`) are so-named because they use *weak references* to their keys/items, rather than normal strong references.

This is only applicable when the keys of a map (or the items in a set) are **objects** (and not primitives like strings or numbers).  Objects in JavaScript are considered equal only by *reference equality*. For example:

```js
const one = { foo: 'bar' };
const two = { foo: 'bar' };
console.log(one == two);
// false
```