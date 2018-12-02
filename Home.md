This module provides implementations of built-in JavaScript/ECMAScript collection types which emit a stream of [rxjs observable] actions as the collections' contents are altered.

* [Array](ObservableArray.md)
* [Set](ObservableSet.md)
* [Map](ObservableMap.md)
* [WeakSet](ObservableWeakSet.md)
* [WeakMap](ObservableWeakMap.md)

In all of the cases above, the 'observable' implementation is a JavaScript subclass of its normal implementation. There are also [two wrappers for weak sets and maps] available which add the ability to clear and/or replace their contents.

[rxjs observable]: https://rxjs-dev.firebaseapp.com/
[two wrappers for weak sets and maps]: WeakCollectionWrappers.md

## The stream of actions
All of the implementations share one property: the action stream. This is an [rxjs BehaviourSubject] which is updated each time the contents of the collection change.

The first value from the subject *always represents the collection's initial state*. Subsequent actions represent changes made to the collection.

For every one of the collections (and wrappers) noted above, the stem is available at the read-only property `actions`.

[Read more about the actions](ObservableActions.md)

[rxjs BehaviourSubject]: https://rxjs-dev.firebaseapp.com/api/index/class/BehaviorSubject