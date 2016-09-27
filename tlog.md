#simpleArk.tlog

API for transactional logger.

* (add-tran! this journal-entry-uuid transaction-name edn-string rsp-chan ark-value) - 
log a transaction, make the new ark-value available for queries and returns the journal-entry-uuid
to the transaction source.
* (tran-seq this) or (tran-seq this position) -
returns a sequence of transactions vectors,
e.g. [journal-entry-uuid, transaction-name, edn-string, next-position].

#simpleArk.tlog0

A basic non-durable transaction logger.

* (builder) - returns a build function for use with comp.

```
  (let [c ((comp
             (ark-db/builder)
             (tlog0/builder)
             (log0/builder))
            {})
        rsp-chan (async/chan 1)]
    (ark-db/init-ark! c "_")
    (tlog/add-tran! c 1 "a" "-" rsp-chan "x")
    (println (async/<!! rsp-chan) (ark-db/get-ark-value c))
    (tlog/add-tran! c 2 "b" "-" rsp-chan "y")
    (println (async/<!! rsp-chan) (ark-db/get-ark-value c))
    (tlog/add-tran! c 3 "c" "-" rsp-chan "z")
    (println (async/<!! rsp-chan) (ark-db/get-ark-value c))
    (println (tlog/tran-seq c))
    (println (tlog/tran-seq c 2)))
```

#simpleArk.tlog1

A non-durable transaction log which uses pub to make the new ark-value available to queries and
return the journal-entry-uuid to the transaction source.

* (builder) - returns a build function for use with comp.

```
  (let [c ((comp
             (ark-db/builder)
             (tlog1/builder)
             (pub0/builder)
             (log0/builder))
            {})
        rsp-chan (async/chan 1)]
    (ark-db/init-ark! c "_")
    (tlog/add-tran! c 1 "a" "-" rsp-chan "x")
    (println (async/<!! rsp-chan) (ark-db/get-ark-value c))
    (tlog/add-tran! c 2 "b" "-" rsp-chan "y")
    (println (async/<!! rsp-chan) (ark-db/get-ark-value c))
    (tlog/add-tran! c 3 "c" "-" rsp-chan "z")
    (println (async/<!! rsp-chan) (ark-db/get-ark-value c))
    (println (tlog/tran-seq c))
    (println (tlog/tran-seq c 2)))
```
