## Recipe

```elisp
(use-package zmq
  :ensure `(zmq :pre-build
                ,(let ((emacs (elpaca--emacs-path)))
                   (list "make" "-e" (when emacs (concat "EMACS=" emacs))))
                :post-build
                ,(let* ((recipe (elpaca<-recipe (elpaca<-create 'zmq)))
                        (repo-dir (elpaca-repo-dir recipe))
                        (build-dir (elpaca-build-dir recipe))
                        (module-file-name (format "emacs-zmq%s" module-file-suffix))
                        (src (file-name-concat repo-dir module-file-name))
                        (dest (file-name-concat build-dir module-file-name)))
                   `(make-symbolic-link ,src ,dest))))
```