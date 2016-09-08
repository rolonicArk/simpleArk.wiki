#simpleArk.log

A log API.

* (fmt this msgs) - formats a log message
* (info! this & s) - log an info message
* (warn! this & s) - log a warn message
* (debug! this & s) - log a debug message
* (error! this & s) - log a error message
* (get-chan this) returns the log channel. May return null.
* (get-msg this) - waits for, and then returns a message from the log channel.
This is a convenience function which just does a (async/<!! (get-chan this)).

#simpleArk.log0

A basic implementation of log.
Log messages are printed.
(And **get-chan** returns null.)

* (builder) - returns a build function for use with comp.

```
  (def c ((comp
            (log0/builder))
           {}))
  (error! c 1 2 3)

>>> :log/error! (1 2 3)
```

#simpleArk.logt

An asynchronous implementation of log, useful for checking the messages being logged.
Logging is done to an async channel.

* (builder) (builder & {:keys [chan] :or {chan (async/chan 100)}}) - 
returns a build function for use with comp.

```
(def c ((comp
          (logt/builder :chan (async/chan 3)))
         {}))

(deftest logt
  (warn! c 1 2 3)
  (def l1 (logt/get-msg c))
  (is (= [:log/warn! 1 2 3] l1)))
```
