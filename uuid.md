#simpleArk.uuid

A uuid API.

* (journal-entry-uuid this) - create a uuid for a journal entry.
* (random-uuid this) - create a random uuid.
* (index-uuid this classifier) - create a uuid for a classifier index.
* (journal-entry-uuid? uuid) - true if the uuid is for a journal entry.
* (random-uuid? uuid) - true if the uuid is a random uuid.
* (index-uuid? uuid) - true if the uuid is for a classifier index.

#simpleArk.uuid0

A basic implementation of uuid.

* (builder) - returns a build function for use with comp.

```
(def ark-db ((comp
               (uuid0/builder))
              {}))

(deftest uuid0
  (def je-uuid0 (journal-entry-uuid ark-db))
  (def random-uuid0 (random-uuid ark-db))
  (def index-uuid0 (index-uuid ark-db :classifier/z))
  (is (thrown? Exception (index-uuid ark-db 1)))
  (is (thrown? Exception (index-uuid ark-db :descriptor/y)))

  (is (journal-entry-uuid? je-uuid0))
  (is (not (journal-entry-uuid? 42)))
  (is (not (journal-entry-uuid? random-uuid0)))
  (is (not (journal-entry-uuid? index-uuid0)))

  (is (random-uuid? random-uuid0))
  (is (not (random-uuid? 42)))
  (is (not (random-uuid? je-uuid0)))
  (is (not (random-uuid? index-uuid0)))

  (is (index-uuid? index-uuid0))
  (is (not (index-uuid? 42)))
  (is (not (index-uuid? je-uuid0)))
  (is (not (index-uuid? random-uuid0))))
```

#simpleArk.uuidi

Uses a simple counter for random uuids, for repeatable test results.

* (lsw uuid) - returns the least significant word, i.e. the counter.
* (builder) - returns a build function for use with comp.

```
(deftest uuid0
  (def ark-db ((comp
                 (uuidi/builder))
                {}))
  (def je-uuid0 (journal-entry-uuid ark-db))
  (def random-uuid0 (random-uuid ark-db))
  (def index-uuid0 (index-uuid ark-db :classifier/z))

  (is (journal-entry-uuid? je-uuid0))
  (is (random-uuid? random-uuid0))
  (is (index-uuid? index-uuid0))

  (is (= 1 (uuidi/lsw random-uuid0)))
  (is (= 2 (uuidi/lsw (random-uuid ark-db))))
  (is (= 3 (uuidi/lsw (random-uuid ark-db))))
  (is (= 4 (uuidi/lsw (random-uuid ark-db)))))
```
