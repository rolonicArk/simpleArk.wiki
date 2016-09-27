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
  (def ark-db0 ((comp
                 (ark-db/builder)
                 (ark-db0/builder)
                 (ark-value0/builder)
                 (closer/builder)
                 (uuidi/builder)
                 (log0/builder))
                {}))
  (ark-db/open-ark! ark-db0)
  (try
    ; ...
    (finally
      (closer/close-all ark-db0)))
```

#simpleArk.ark-dba0

An asynchronous and non-durable implementation of ark-db.

* (builder & {:keys [tran-chan name] :or {tran-chan (async/chan 100) name "ark-dba0"}}) - 
returns a build function for use with comp.

```
  (def ark-dba0 ((comp
                 (ark-db/builder)
                 (ark-dba0/builder)
                 (ark-value0/builder)
                 (uuidi/builder)
                 (closer/builder)
                 (log0/builder))
                {}))
  (ark-db/open-ark! ark-dba0)
  (try
    ; ...
    (finally
      (closer/close-all ark-dba0))))
```

#simpleArk.ark-dba1

An asynchronous implementation of ark-db that uses a transaction log.

* (builder & {:keys [tran-chan name] :or {tran-chan (async/chan 100) name "ark-dba1"}}) - 
returns a build function for use with comp.

```
  (def ark-dba1 ((comp
                 (ark-db/builder)
                 (ark-dba1/builder)
                 (tlog0/builder)
                 (ark-value0/builder)
                 (uuidi/builder)
                 (closer/builder)
                 (log0/builder))
                {}))
  (ark-db/open-ark! ark-dba1)
  (try
    ; ...
    (finally
      (closer/close-all ark-dba1)))
```