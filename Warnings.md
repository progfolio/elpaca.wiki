# Dealing with warnings

## Duplicate Item Warnings

> Duplicate item queued: [ITEM] 

If you encounter this warning, you most likely have multiple declarations attempting to queue the same item.
e.g.

```emacs-lisp
(use-package example)
;; later on...
(use-package example)
```

To fix this warning, combine the declarations into a single declaration:

```emacs-lisp
(use-package example)
```

> ITEM previously queued as a dependency of: (DEPENDENTS)

Elpaca normally queues all packages prior to processing any of them.
This ensures the version of the package the user explicitly requests is installed even if a package declared before it needs that package as a dependency. e.g.

```emacs-lisp
(elpaca a) ;; requires b
(elpaca (b :branch "development")) ;; this version of "b" is queued
```

`elpaca-wait` processes all of the queued packages up to the point it is called.
Therefore, it can't know about packages which are queued after the point where it is called.
e.g.

```emacs-lisp
(elpaca a) ;; requires b
(elpaca-wait) ;; "a" is installed, "b" is installed as a dependency.
(elpaca b) ;; Elpaca warns about duplicate item here, because "b" has already been installed.
```

There are two ways to avoid this:

Rearrange declarations so a package's dependents come after it. e.g.

```emacs-lisp
(elpaca b) ;; queued before "a's" dependencies are checked.
(elpaca a) ;; "b" already queued at this point.
```
A list of a package's dependents can be obtained via the `elpaca-info` or `elpaca-dependents` commands.

A better solution is to move all declarations which require `elpaca-wait` before other declarations.
This way, blocking is minimized and the benefit of the queue system is maximized.

## Installer Version Mismatch

>  "Elpaca installer version mismatch"

This means the version of the installer in your init file is out of date.
To solve this, review the [installer](https://github.com/progfolio/elpaca#installer) script, and replace the installer in your init with it.
The warning should no longer appear after saving your init and restarting Emacs.