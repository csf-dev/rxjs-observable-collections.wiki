The built-in JavaScript types `WeakMap` and `WeakSet` ([why use weak collections at all?]) have a limitation which could make them less-useful in a reactive application, that is the inability to clear or replace their contents 'inline'.  The only way to clear or replace a weak collection's contents is to drop the collection object and to create a new one.  However, if subscribers were observing the original collection, now they have a subscription to a 'dead' object and don't have a subscription to its replacement.

This is solved by using a wrapper object.  The rxjs observable collections module provides an observable wrapper for WeakSet and another for WeakMap.  They are named `ObservableClearableWeakSetWrapper` and `ObservableClearableWeakMapWrapper`.

These two wrapper classes *are not subclasses* of `WeakSet` and `WeakMap` (as [`ObservableWeakSet`] & [`ObservableWeakMap`] are).  They do expose *all of the same functionality* (properties, functions and constructor parameters) as `ObservableWeakSet` & `ObservableWeakMap` though.  The two wrapper classes also offer both `clear` and `replaceContents` functions, which provide the same functionality as their counterpart non-weak observable collections.

[why use weak collections at all?]: WhyWeakCollections
[`ObservableWeakSet`]: ObservableWeakSet
[`ObservableWeakMap`]: ObservableWeakMap