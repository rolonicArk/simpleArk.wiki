The ark is a non-SQL database or, more specifically, a non-datomic database. The value of the ark is a persistent, immutable data structure. So when the ark is "updated", the previous value is unchanged though the ark now has a new value. Updates to the ark are transactional, with each transaction creating an entry in the transaction log which is then evaluated. Transactions consist of a keyword identifier, an edn string of optional parameters and a UUID holding the timestamp for when the transaction was evaluated.

Re-evaluating the transaction log recreates the ark. And by preserving the timestamp of when each transaction was originally evaluated, the recreated ark can have a value that is equivalent to the original value.

The ark holds a set of entities, which we call **Rolons**. The content of a rolon is a collection of property values, which change over time. for each property then there is a collection of values, keyed by the time of the change. There are three types of rolons: application rolons, journal rolons and index rolons. Journal rolons are created when a transaction is evaluated and are a superset of the transaction log entry.

Property values are usually scalars rather than structures, as otherwise the entire structure would be replicated with each change. Property paths are used to identify properties and they are vectors, the first element being a keyword and the remaining elements serving as the path within a structure. Rolons then hold structures as fully destructured properties.

Properties are of two types, classifiers and descriptors. Think of descriptors as the content of a rolon, while classifiers are used to identify a rolon. The paths for classifier properties are vectors with only one element. And for every classifier name there is an index rolon which can be used to identify all the rolons holding each value for that classifier.

## Mapish

The API for the ark-value component is defined using the mapish structure. This is a structure similar to sorted-map in its behavior, though it does not support all the operations of a map. But it does have a few enhancements as well:

* Mapish uses a vector comparator function which orders vectors by value rather than by vector length. So [:descriptor/foo 1 42] comes before [:descriptor/foo 2] rather than after--which is clojure's default ordering for vectors.
* Mapish supports sub-maps with the mi-sub function, which works a lot like clojure's own [subseq](https://clojuredocs.org/clojure.core/subseq) with a range of property paths.
* Mapish also supports sub-maps with the mi-sub function which select a range of property paths using a prefix path. So for example, you can select all the properties whose paths have the same first element, like [:descriptor/foo].

Mapish is sometimes implemented over a sorted map, but sometimes it is a virtual structure implemented over the property change structures of a rolon. This allows you to access the values of the properties of a rolon for any given time.

## Transactions

As the value of the ark is an immutable, all functions which update the ark's value return a new value. But assigning a new value to the ark only takes place when a transaction is evaluated. So outside the scope of a transaction, functions which update the ark's value have little use.

Transactions are implemented using the eval-transaction [multi-method](http://clojure.org/reference/multimethods). Here for example is the definition of a Hello world transaction:

```
(defmethod ark-value/eval-transaction ::hello-world!
  [ark-value n s]
  (println "Hello," s)
  (let [je-uuid (ark-value/get-current-journal-entry-uuid ark-value)]
    (ark-value/update-property ark-value je-uuid [:classifier/headline] "Just for fun!")))
```

