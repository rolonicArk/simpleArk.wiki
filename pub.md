#simpleArk.pub

API for transaction publisher.

* (publish! this ark-value v) -
make the new ark-value available for queries and returns the journal-entry-uuid to the transaction source,
where v is a vector of multiple [response-channel journal-entry-uuid] pairs.

#simpleArk.pub0

Basic implementation of pub.

* (builder) - returns a build function for use with comp.

```
  (let [c ((comp
             (ark-db/builder)
             (pub0/builder))
            {})
        rsp-chan (async/chan 10)]
    (ark-db/init-ark! c "_")
    (pub/publish! c "x" [[rsp-chan 1]])
    (println (async/<!! rsp-chan) (ark-db/get-ark-value c))
    (pub/publish! c "z" [[rsp-chan 2] [rsp-chan 3]])
    (println (async/<!! rsp-chan) (ark-db/get-ark-value c))
    (println (async/<!! rsp-chan) (ark-db/get-ark-value c)))
```
