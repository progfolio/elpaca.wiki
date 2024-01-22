# Migrating from Straight.el to Elpaca

## Use-package Integration

Elpaca integrates with use-package similarly to how straight.el does.
`elpaca-use-package-mode` installs the `:elpaca` use-package keyword.
Specifying `:elpaca nil` in a use-package declaration temporarily turns off `elpaca-use-pacakge-mode` for that declaration.
For example, when configuring a built-in feature:

```emacs-lisp
(use-package example-built-in-feature
  :elpaca nil
  :config ;etc
)
```

## Asynchronicity

Because Elpaca does most of its work asynchronously, you may need to rework configuration which relied on straight's synchronicity.
For example, in order to use Elpaca's use-package integration at the top-level of your init file, you'll need to call `elpaca-wait`.
This will block until Elpaca processes everything it has queued up to the point of the call.

```emacs-lisp
(elpaca elpaca-use-package
  ;;Enable Elpaca's use-package support
  (elpaca-use-package-mode)
  ;;Assume :elpaca t unless other value provided
  (setq elpaca-use-package-by-default t))
;; Block until package is installed/activated so we can use it at the top-level below.
(elpaca-wait)
;; Now we can use the :elpaca use-package keyword.
;; You'll want to call `elpaca-wait` after other packages which are required at the top-level of your init.
;; For example, general.el is a popular keybinding library which adds its own use-package keyword.
(use-package general)
;; wait so we can use the :general use-package keyword below
(elpaca-wait)
;; :general use-package keyword can be used below
```

If you're making use of `after-init-hook` and/or `emacs-startup-hook` see
the wiki page on [startup hooks](https://github.com/progfolio/elpaca/wiki/after-init-hook%3F-emacs-startup-hook%3F)

## Package Versioning

Straight.el does not currently check that a package's dependencies meet its minimum version requirements.
Elpaca does. See the [warnings and errors](https://github.com/progfolio/elpaca/wiki/Warnings-and-Errors) and [troubleshooting](https://github.com/progfolio/elpaca/wiki/Troubleshooting) pages for solutions to common possible errors.


## Recipe keyword differences

The following straight.el recipe keywords do not exist in Elpaca:

- `:flavor`
- `:includes`
- `:source`
- `:type`
   If you were using `:type built-in`, you may need to push the package's features to `elpaca-ignored-dependencies` to prevent Elpaca from installing them as a dependency of another package. For example:
 
   ```emacs-lisp
   (cl-pushnew 'org elpaca-ignored-dependencies)
   ;; Packages which depend on Org will not install the development version.
   ```
   
- `:upstream`

The following straight.el recipe keywords have different semantics in Elpaca:

- `:depth` only accepts `nil` and integer arguments
- `:inherit` accepts nil, t, a menu symbol or list of menu symbols, subsuming straight.el's `:source` keyword.

The following straight.el recipe keywords are replaced in Elpaca:

- `:fork` is replaced by `:remotes`
- `:source is replaced by `:inherit`

