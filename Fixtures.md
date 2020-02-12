Sometimes you need to run a test that changes the state of the global environment. To fix the environment again, cardiogram has a few macros wrapping `unwind-protect`. If you're using [Ultralisp](ultralisp.org). You can use cardiogram's fixtures as a separate system using `(ql:quickload :cardiogram/fixtures)`.

### Macro `(with-fixes symbols &body body)`

The `with-fixes` macro evaluates `body` in a `progn`. After that, it fixes any variables, functions or macros bound to the `symbols`. Additionally one can specify what specific fix to use for a symbol by name. The built in fix names are:

| Name | Fixes |
|------|-------|
|`macro`| macro-function |
|`value`| symbol-value |
|`function`| symbol-function|

### Example

```
(defvar var 4)

(defun var (x)
  (+ x 3))

(defun fun (x)
  (1+ x))

(defmacro mac (x)
  (let ((y x))
    `(* ,y ,y)))

(with-fixes ((var value) fun mac)
  (setf var 5)

  (defun var (x)
    (- x 2))

  (defun fun (x)
    (1- x))

  (defmacro mac (x)
    (let ((y x))
      `(* ,y ,y ,y)))

  (format t "~a, ~a, ~a, ~a" var (var var) (fun var) (mac var)) ; -> 5 3 4 125

(format t "~a, ~a, ~a, ~a" var (var var) (fun var) (mac var)) ;  -> 4 7 5 16
```

### Environments with automatic fixes.

Also, there are macros that automatically compute fixes for symbols whose `symbol-name` starts with `f!`. They are `f!let`, `f!let*`, `f!block` and `f!labels`.

```
*global-var* ; -> 4

(f!let (...)
  (setf *global-var* 'symbol)
  (setf f!*global-var* "something else"))

*global-var* ; -> 4
```

Notice how prepending the variable name once anywhere inside the `f!let` is sufficient. Specifying a fix name isn't available inside these environments.

### Defining new fixes

You can define your own ways of fixing symbols with the `defix` macro. A fix is a function that takes one argument, a symbol, and returns a form to be expanded as a macro inside `unwind-protect`. The following example of `defix` uninterns a symbol from the current *package*.

```
; (defix name args &body body)
; where args must be a list of 1 element

(defix unintern (c)
  (when (find-symbol (symbol-name c) *package*)
    `(unintern ,c *package*))
```