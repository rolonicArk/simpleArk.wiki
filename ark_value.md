The ark is a non-SQL database or, more specifically, a non-datomic database. The value of the ark is a persistent, immutable data structure. So when the ark is "updated", the previous value is unchanged though the ark now has a new value. Updates to the ark are transactional, with each transaction creating an entry in the transaction log which is then evaluated. Transactions consist of a keyword identifier, an edn string of optional parameters and a UUID holding the timestamp for when the transaction was evaluated.

Re-evaluating the transaction log recreates the ark. And by preserving the timestamp of when each transaction was originally evaluated, the recreated ark can have a value that is equivalent to the original value.

The ark holds a set of entities, which we call **Rolons**. The content of a rolon is a collection of property values, which change over time. For each property then there is a collection of values, keyed by the time of the change. There are three types of rolons: application rolons, journal rolons and index rolons. Journal rolons are created when a transaction is evaluated and are a superset of the transaction log entry.

Property values are usually scalars rather than structures, as otherwise the entire structure would be replicated with each change. Property paths are used to identify properties and they are vectors, the first element being a keyword and the remaining elements serving as the path within a structure. Rolons then hold structures as fully destructured properties.

Properties are of two types, classifiers and descriptors. Think of descriptors as the content of a rolon, while classifiers are used to identify a rolon. The paths for classifier properties are vectors with only one element. All descriptor keywords are under the namespace, *content*. 

Several namespaces are used for classifiers: *index*, *bi-rel*, *rel* and *inv-rel*. When ta classifier is an index, the namespace is *index* and an index rolon is maintained for accessing rolons by the value of the index classifiers. Otherwise a pair of classifiers define a relationship between two rolons and no index is maintained. Relationships can be either bidirectional or asymmetrical and the classifiers are always created in pairs. For bidirectional relationships, the *bi-rel* classifier is used; for asymmetrical relationships, the *rel* and *inv-rel* namespaces are used. The values of relationship classifiers must be UUIDs.

For example, the modified relation connects a journal entry rolon to the rolons which it has modified. This is implemented with the classifiers *:rel/modified* and *:inv-rel/modified*.

## Mapish

The API for the ark-value component is defined using the mapish structure. This is a structure similar to sorted-map in its behavior, though it does not support all the operations of a map. But it does have a few enhancements as well:

* Mapish uses a vector comparator function which orders vectors by value rather than by vector length. So [:descriptor/foo 1 42] comes before [:descriptor/foo 2] rather than after--which is clojure's default ordering for vectors.
* Mapish supports sub-maps with the mi-sub function, which works a lot like clojure's own [subseq](https://clojuredocs.org/clojure.core/subseq) with a range of property paths.
* Mapish also supports sub-maps with the mi-sub function which select a range of property paths using a prefix path. So for example, you can select all the properties whose paths have the same first element, like [:descriptor/foo].

Mapish is sometimes implemented over a sorted map, but sometimes it is a virtual structure implemented over the property change structures of a rolon. This allows you to access the values of the properties of a rolon for any given time. In general, the implementation will vary so the **(ark-value/create-mi ark-value & keyvals)** method should be used to create the appropriate structure.)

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

There are three arguments passed to the transaction:

1. The current value of the ark.
1. The keyword identifying the transaction. And
1. A string, typically an edn string, though not in this case.

The return value is the updated value for the ark.

Invoking a transaction is done by calling process-transaction, and is thread-safe:

```
  (def hello-je-uuid (ark-db/process-transaction! ark-db ::hello-world! "Fred"))
```

There are 3 arguments passed to process-transaction:

1. The ark to which the transaction is to be applied.
1. The keyword identifying the transaction. And
1. A string, typically an edn string, though not in this case.

The return value is a timestamp of when the transaction was evaluated, in the form of a UUID. This UUID is also the identifier assigned to the journal entry rolon that was created when the transaction was evaluated.

Transactions can also abort by throwing an exception:

```
(defmethod ark-value/eval-transaction ::trouble!
  [ark-value n s]
  (println "throwing exception")
  (throw (new IllegalArgumentException)))
```

Any exception thrown while evaluating a transaction is passed back to the process-transaction function, which rethrows it:
```
  (try
    (ark-db/process-transaction! ark-db ::trouble! "eek!")
    (println ">>> did not receive expected exception")
    (catch Exception e
      (println "got expected exception")))
```

The ark-value component also defines convenience transactions for updating and deleting a rolon. And if the rolon does not exist, updating the rolon will also create it:

```
  (def bob-uuid (uuid/random-uuid ark-db))

  (def make-bob-je-uuid
    (ark-db/process-transaction!
      ark-db
      :ark/update-rolon-transaction!
      (prn-str
        [bob-uuid
         {[:classifier/headline] "make bob"}
         {[:descriptor/age] 8
          [:classifier/name] "Bob"
          [:descriptor/brothers "John"] true
          [:descriptor/brothers "Jeff"] true}])))

  (ark-db/process-transaction!
    ark-db
    :ark/update-rolon-transaction!
    (prn-str
      [bob-uuid
       {[:classifier/headline] "bob update 1"}
       {[:classifier/headline] "kissing is gross!"}]))

  (def destroy-bob-je-uuid
    (ark-db/process-transaction!
      ark-db
      :ark/destroy-rolon-transaction!
      (prn-str
        [bob-uuid
         {[:classifier/headline] "destroy bob"}])))
```

A few points to note here:

* The UUID for the Bob rolon is created outside of the scope of a transaction and is passed in as the first value in the edn string for both the update and destroy transactions.
* The second value in the update transaction edn string is a map which holds the properties to be assigned to the rolon; the third value is a map which holds the properties to be assigned to the journal entry rolon.
* The destroy transaction has only one map in the edn string. That map holds the properties to be assigned to the journal entry.
* The first update transaction above illustrates how to assign a set to a property. In this case the set name is *brothers* and the members of the set are *John* and *Jeff*.
* The rolon created above was given a name, *Bob*, which was assigned to the classifier property :classifier/name. When a value is assigned to a classifier property on a rolon, the index rolon for that property is updated with the property value and the UUID of that rolon. More on this later.

## Updates

There are 4 functions for updating the value of the ark. However, they must be called withing the scope of a transaction to have any effect.

### (make-rolon ark-value rolon-uuid properties)

1. ark-value is the value of the ark to be updated.
1. rolon-uuid is the UUID of the rolon to be updated.
1. properties is a Mapish structure whose keys are property paths.

Returns the updated ark-value which contains the changes.

### (destroy-rolon ark-value rolon-uuid)

1. ark-value is the value of the ark to be updated.
1. rolon-uuid is the UUID of the rolon to be updated.

Returns the updated ark-value which contains the changes.

### (update-properties ark-value rolon-uuid properties)

1. ark-value is the value of the ark to be updated.
1. rolon-uuid is the UUID of the rolon to be updated.
1. properties is a Mapish structure whose keys are property paths.

Returns the updated ark-value which contains the changes.

### (update-property ark-value rolon-uuid property-path property-value)

1. ark-value is the value of the ark to be updated.
1. rolon-uuid is the UUID of the rolon to be updated.
1. property-path is a vector that identifies a property.
1. property-value is typically a scalar which is the value of a destructured property.

Returns the updated ark-value which contains the change.

### (update-relation ark-value relation-name from-uuid to-uuid symmetrical add)

1. ark-value is the value of the ark to be updated.
1. relation-name is the keyword name of the keyword(s) defining the relationship.
1. fromm-uuid is the UUID of the rolon that the relationship connects from.
1. to-uuid is the UUID of the rolon that the relationship connects to.
1. symmetrical is true for symmetrical relationships, and false for asymmetrical relationships. (bi-rel vs rel and inv-rel.)
1. add is true is true when creating the relationship, and false when removing the relationship.

Returns the updated ark-value which contains the change.

### Example

The destroy rolon transaction makes use of both the update-properties and the destroy-rolon functions:

```
(defmethod eval-transaction :ark/destroy-rolon-transaction!
  [ark-value n s]
  (let [je-uuid (get-current-journal-entry-uuid ark-value)
        [uuid je-properties-map] (read-string s)
        je-properties (create-mi ark-value [:classifier/headline] (str "destroy rolon " s))
        je-properties (into je-properties je-properties-map)]
    (-> ark-value
        (update-properties je-uuid je-properties)
        (destroy-rolon uuid))))
```

Note that the properties for the journal entry are passed in an edn string as a map and then put into a Mapish structure before calling update-properties.

## Queries

### (ark-db/get-ark-value ark-db)

The get-ark-value function returns the latest ark value and is the first function called when making a database query. Not useful within the scope of a transaction.

### (select-time ark-value je-uuid)

The select-time function returns an earlier version of ark-value. Useful for queries of past time. Successive calls to this function can only visit earlier times, never later times. Can not be used within a transaction to unwind the ark to an earlier state.

### (get-selected-time ark-value)

Returns the selected time UUID, or nil if select-time has not been called.

### (get-journal-entries ark-value)

Returns a mapish of all the journal entry rolons up to (and including) the selected time.

### (get-indexes ark-value)

Returns a mapish of all the index rolons.

### (get-random-rolons ark-value)

Returns a mapish of all the application rolons.

### (get-rolon ark-value uuid)

Returns the identified rolon, or nil.

### (get-rolon-uuid rolon)

Returns the UUID of a rolon.

### (get-changes-by-property ark-value rolon-uuid property-path)

Returns a mapish with the values of the named property, keyed by timestamp UUID. Useful for exploring changes over time.

### (get-changes-by-property ark-value rolon-uuid)

Returns a mapish of all property changes, keyed by property path. The values are mapish holding all the property values, keyed by timestamp UUID.

### (get-property-value ark-value rolon-uuid property-path)

Returns the latest value of a property, or the value of the selected time if get-selected-time was called.

### (get-property-values ark-value rolon-uuid)

Returns a mapish of the latest properties of a rolon, or the values for the selected time if get-selected-time was called. The returned mapish holds the (scalar) values of the properties, keyed by property path.

### (index-lookup ark-value index-uuid value)

Returns a lazy sequence of the UUIDs of rolons having the given value within the specified index for the current or selected time.

### (get-index-uuid ark-value index-name)

Returns the UUID of an index rolon for the given classifier name, or nil.

### (name-lookup ark-value rolon-name)

Returns a lazy sequence of the UUIDs of a rolons with the given name assigned as the value of the [:classifier/name] property for the current or selected time.

### (get-descriptor-index ark-value index-uuid)

Returns a lazy sequence of [value uuid], where uuid is the UUID of a rolon listed by the given index rolon as having the assigned value at the present or selected time for the classifier property of that index.

### (get-related-uuids ark-value uuid relation-keyword)

Returns a lazy seq of the related UUIDs.
