#simpleArk.log

A log API.

* (fmt this msgs) - formats a log message
* (info! this & s) - log an info message
* (warn! this & s) - log a warn message
* (debug! this & s) - log a debug message
* (error! this & s) - log a error message

#simpleArk.log0

A basic implementation of log.
Log messages are printed.

* (builder) - returns a build function for use by comp.

```
  (def c ((comp
            (log0/builder))
           {}))
  (error! c 1 2 3)

>>> :log/error! (1 2 3)
```

#simpleArk.logt

An asynchronous implementation of log, useful for checking the messages being logge.
Logging is done to an async channel.

* (get-chan this) returns the log channel.
* (get-msg this) - waits for, and then returns a message from the log channel.
This is a convenience function which just does a (async/<!! (get-chan this)).
* (builder) (builder & {:keys [chan] :or {chan (async/chan 100)}}) - 
returns a build function for use by comp.
chan is optional, with a default of (async/chan 100).

```
(deftest logt
  (def c ((comp
            (logt/builder :chan (async/chan 3)))
           {}))
  (warn! c 1 2 3)
  (def l1 (logt/get-msg c))
  (is (= [:log/warn! 1 2 3] l1)))
```
