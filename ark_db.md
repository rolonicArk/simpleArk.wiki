#simpleArk.ark-db

API for the ark database.

* (open-ark! this) open the ark database. 
To subsequently close, use ([[closer]]/close-all this).
* (process-transaction! this transaction-name edn-string) or 
(process-transaction! this journal-entry-uuid transaction-name edn-string) - process a transaction.
The journal-entry-uuid is provided only when rebuilding a database from the transaction log.
In both cases, it is the journal-entry-uuid which is returned.
* (get-ark-value this) returns the value of the database. Used for queries.
* (builder) - compose the ark database factory.
* (update-ark-db this je-uuid transaction-name edn-string) common code used by implementations of ark-db. 
* (init-ark! this ark-value) common code used by implementations of ark-db.
