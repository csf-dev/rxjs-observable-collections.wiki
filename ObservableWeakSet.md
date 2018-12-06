The **ObservableWeakSet** class is very similar to the [ObservableSet] class, and much of the documentation for that applies to the 'weak' version, including:

* The way its constructor parameters are passed, and how they are used
* The properties exposed by the object
* Most of the available functions

[ObservableSet]: ObservableSet

## Differences
As a weak collection, this class *does not expose* the `clear` or `replaceContents` functions. These are unavailable for weak sets.

If you wish to use an observable weak set but retain the ability to clear or replace its contents then you must use [the clearable wrapper class].

[the clearable wrapper class]: WeakCollectionWrappers