# :shadows

Useful for when the package being installed loads a feature which is already loaded in the user's session. e.g. a core Emacs package.

``` emacs-lisp
(defun +elpaca-recipe-keyword-:shadows (recipe)
  (when-let* ((feature (plist-get recipe :shadows)))
    (when (eq feature t) (setq feature (plist-get recipe :id)))
    (let ((build (plist-get recipe :build)))
      `(:build ,(append (if (keywordp (car build)) (list build) build)
                        `((:before elpaca-activate
                                   ,(lambda (e)
                                      (when (featurep feature)
                                        (elpaca-note e (format "Unloading previously loaded feature %s" feature))
                                        (unload-feature feature t))
                                      (elpaca-continue e)))))))))

(add-to-list 'elpaca-recipe-functions #'+elpaca-recipe-keyword-:shadows)
```

`:shadows t` will attempt to unload the feature named by the Elpaca ID.
e.g.

```emacs-lisp
;; unloads the "example" feature prior to activating the version installed by Elpaca.
(elpaca (example :shadows t))
```

`:shadows` also accepts a symbol name for the case where the feature name is not the same as the package ID.

```emacs-lisp
;; The "other" feature will be unloaded prior to loading the version installed by Elpaca.
(elpaca (example :shadows other)
```

