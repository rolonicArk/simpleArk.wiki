#simpleArk.ark-db

API for the ark database.

* (open-ark! this) open the ark database. 
To subsequently close, use ([[closer]]/close-all this).
* (process-transaction! this transaction-name edn-string) or 
(process-transaction! this journal-entry-uuid transaction-name edn-string) - process a transaction.
The journal-entry-uuid is provided only when rebuilding a database from the transaction log.
In both cases, it is the journal-entry-uuid which is returned.
* (async-process-transaction! this transaction-name edn-string response-channel) - process a 
transaction asynchronously. On completion, either a journal entry uuid or an Exception is 
returned via the response channel. Optional.
* (get-ark-value this) returns the value of the database. Used for queries.
* (builder) - compose the ark database factory.
* (update-ark-db this je-uuid transaction-name edn-string) common code used by implementations of ark-db. 
* (init-ark! this ark-value) common code used by implementations of ark-db.

#simpleArk.ark-db0

A synchronous and non-durable implementation of ark-db. 
Does not support async-process-transaction!.

* (builder) - returns a build function for use with comp.

```
  (def ark-db ((comp
                 (ark-db/builder)
                 (ark-db0/builder)
                 (ark-value0/builder)
                 (uuidi/builder)
                 (logt/builder))
                {}))
  (ark-db/open-ark! ark-db)
  (try
    (test0 ark-db)
    (finally
      (closer/close-all ark-db)))
```