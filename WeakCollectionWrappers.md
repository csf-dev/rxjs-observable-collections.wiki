The built-in JavaScript types `WeakMap` and `WeakSet` have a limitation which could make them less-useful as observable collections. This is the inability to clear/replace their contents.

If the collection instance itself is replaced then any subscriptions to that collection are now pointing to an old object, and will not emit actions when the new collection is modified.