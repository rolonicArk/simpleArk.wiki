#simpleArk.closer

The closer component is used to close components in the reverse of the order opened.

* (open-component this name close) - pushes the close function onto a stack.
**name** identifies the component that has been opened.
* (close-all this) - pops and calls all the close functions on the stack.
* (builder) - returns a build function for use with comp.

```
(deftest closer
  (let [this ((comp
                (closer/builder)
                (logt/builder)) {})]
    (closer/open-component this "a" #(info! % "close a"))
    (closer/open-component this "b" #(info! % "close b"))
    (closer/open-component this "c" #(info! % "close c"))
    (is (= [:log/info! "opening a"] (logt/get-msg this)))
    (is (= [:log/info! "opening b"] (logt/get-msg this)))
    (is (= [:log/info! "opening c"] (logt/get-msg this)))
    (closer/close-all this)
    (is (= [:log/info! "closing c"] (logt/get-msg this)))
    (is (= [:log/info! "close c"] (logt/get-msg this)))
    (is (= [:log/info! "closing b"] (logt/get-msg this)))
    (is (= [:log/info! "close b"] (logt/get-msg this)))
    (is (= [:log/info! "closing a"] (logt/get-msg this)))
    (is (= [:log/info! "close a"] (logt/get-msg this)))
    ))
```