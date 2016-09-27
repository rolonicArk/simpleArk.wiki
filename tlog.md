#simpleArk.tlog

API for transactional logger.

* (add-tran! this journal-entry-uuid transaction-name edn-string rsp-chan ark-value) - 
log a transaction and make the new ark-value available for queries.
* (tran-seq this) or (tran-seq this position) -
returns a sequence of transactions vectors,
e.g. [journal-entry-uuid, transaction-name, edn-string, next-position].