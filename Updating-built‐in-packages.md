Elpaca does not automatically update built-in packages when installing other packages.
If a newer version of a built-in package is required, explicitly add a declaration for that package to your init file.

e.g.

```emacs-lisp
(elpaca compat) ;; install the latest version of the compat library
```
