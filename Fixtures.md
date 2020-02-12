Sometimes you need to run a test that changes the state of the global environment. To fix the environment again, cardiogram has a few macros wrapping `unwind-protect`. If you're using [Ultralisp](ultralisp.org). You can use cardiogram's fixtures as a separate system with:

```
(ql:quickload :cardiogram/fixtures)

; You can use the nickname of the package
(use-package :cardiogram/fixtures)
(use-package :cardiofix)
```



### Macro `(with-fixes symbols &body body)`

The `with-fixes` macro evaluates `body` in an implicit `progn`. After that, it fixes any variables, functions or macros bound to the `symbols`.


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

Additionally, one can specify what fixes to use on a given symbol. The `:only` command tells cardiogram to only use the fixes specified. The `:all-but` command tells cardiogram to use all but the specified fixes. With `all` Cardiogram uses all the fixes for the symbol. Lastly the `:and` command tells Cardiogram to use all *automatic fixes* plus the specified ones.

```
(with-fixtures ((a :only value function) 
                (c :all-but unintern)
                (d :all)
                (e :and unintern))
  ...)
```

There are two kinds of fixes, automatic fixes, and manual fixes. Automatic fixes are run automatically and don't need to be specified. They are the ones that Cardiogram automatically uses when calling `with-fixtures` without commands. One can change a fix from automatic to manual or vice versa using the `fix-autop` function:

```
(setf (fix-autop (symbol-fix 'value)) nil)
```

The following are the fixes included with Cardiogram.

| Name | Fixes | Type |
|------|-------| - |
|`macro`| macro-function | Automatic |
|`value`| symbol-value | Automatic |
|`function`| symbol-function| Automatic |
|`unintern`| uninterns the symbol | Manual |

### Environments with automatic fixes.

Also, there are macros that automatically compute fixes for symbols whose `symbol-name` starts with `f!`. They are `f!let`, `f!let*`, `f!block` and `f!labels`.

```
*global-var* ; -> 4

(f!let (...)
  (setf *global-var* 'symbol)
  (setf f!*global-var* "something else"))

*global-var* ; -> 4
```

Notice how prepending the variable name once anywhere inside the `f!let` is sufficient. Specifying fix commands isn't available inside these environments.

### Defining new fixes

You can define your own ways of fixing symbols with the `defix` macro. A fix is a function that takes one argument, a symbol, and returns a form to be expanded as a macro inside `unwind-protect`. The following example of `defix` uninterns a symbol from the current *package*. Fixtures are automatic by default, to define them as manual you can use the optional keyword `:auto`.

```
; (defix name args &body body)
; where args must be a list of 1 element

(defix unintern (c :auto nil)
  (when (find-symbol (symbol-name c) *package*)
    `(unintern ,c *package*))

(defix unintern (c) ; This defines the fixture as automatic
  (when (find-symbol (symbol-name c) *package*)
    `(unintern ,c *package*))
```