The ark is a non-SQL database or, more specifically, a non-datomic database. The value of the ark is a persistent, immutable data structure. So when the ark is "updated", the previous value is unchanged though the ark now has a new value. Updates to the ark are transactional, with each transaction creating an entry in the transaction log which is then evaluated. Re-evaluating the transaction log then will recreate the ark.

The ark holds a set of entities, which we call **Rolons**. The content of a rolon is a collection of property values, which change over time. for each property then there is a collection of values, keyed by the time of the change.

Property values are usually scalars rather than structures, as otherwise the entire structure would be replicated with each change. Property paths are used to identify properties and they are vectors, the first element being a keyword and the remaining elements serving as the path within the structure. Rolons then hold structures as fully destructured properties.

Properties are of two types, classifiers and descriptors. Think of descriptors as the content of a rolon, while classifiers are used to identify a rolon. The paths for classifier properties are vectors with only one element. And for every classifier name there is an index rolon which can be used to identify all the rolons holding each value for that classifier.
