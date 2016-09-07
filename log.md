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

#simpleArk.logt

An asynchronous implementation of log, useful for checking the messages being logge.
Logging is done to an async channel.

* (get-msg this) - Waits for, and then returns a message from the log channel.
* (builder) (builder chan) - returns a build function for use by comp.
chan is optional, with a default of (async/chan 100).
