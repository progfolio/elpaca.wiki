The following are custom Elpaca build steps which may be useful for particular builds.
These build steps can be used on a per-package basis via the [:build recipe keyword](https://github.com/progfolio/elpaca/blob/master/doc/manual.md#recipe-keyword-build), or globally by customizing the `elpaca-default-build-steps` variable. 

## Building an Info manual from a package's README.org

```emacs-lisp
;; Defines +elpaca-readme-to-info as a build step function
(elpaca-defscript +elpaca-readme-to-info (:type elisp :dir repo)
  (when (file-exists-p "./README.org")
    (with-temp-buffer
      (insert-file-contents (expand-file-name "./README.org"))
      (goto-char (point-min))
      (when (re-search-forward "^[ \t]*#\\+texinfo_filename:" nil t)
        (require 'ox-texinfo) (org-texinfo-export-to-info)))))
```

Example usage:

```emacs-lisp
(elpaca (taxy :repo "https://github.com/alphapapa/taxy.el"
              :build (:after elpaca--check-version +elpaca-readme-to-info)))
```
