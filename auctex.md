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