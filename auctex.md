# Recipe

The `auctex` package requires a special recipe, and the current recommended recipe as of Dec 27, 2023 (see [comment](https://github.com/progfolio/elpaca/issues/191#issuecomment-1870453017)) is:

```elisp
(auctex :pre-build (("./autogen.sh")
                    ("./configure"
                     "--without-texmf-dir"
                     "--with-packagelispdir=./"
                     "--with-packagedatadir=./")
                    ("make"))
        :build (:not elpaca--compile-info) ;; Make will take care of this step
        :files ("*.el" "doc/*.info*" "etc" "images" "latex" "style")
        :version (lambda (_) (require 'tex-site) AUCTeX-version))
```

As of Apr 28, 2024 a simpler recipe can be used,
```emacs-lisp
(auctex :repo "https://git.savannah.gnu.org/git/auctex.git" :branch "main"
        :pre-build (("make" "elpa"))
        :build (:not elpaca--compile-info) ;; Make will take care of this step
        :files ("*.el" "doc/*.info*" "etc" "images" "latex" "style")
        :version (lambda (_) (require 'tex-site) AUCTeX-version))
```
See https://lists.gnu.org/archive/html/auctex-devel/2024-04/msg00089.html and the other messages in the thread.

As of AUCTeX version 14.0.7 (Oct 5, 2024), the variable `AUCTeX-version` has been moved out of `tex-site.el` and into `auctex.el`. Thus the `:version` form of the above recipe should be modified slightly.
```emacs-lisp
(auctex :repo "https://git.savannah.gnu.org/git/auctex.git" :branch "main"
        :pre-build (("make" "elpa"))
        :build (:not elpaca--compile-info) ;; Make will take care of this step
        :files ("*.el" "doc/*.info*" "etc" "images" "latex" "style")
        :version (lambda (_) (require 'auctex) AUCTeX-version))
```