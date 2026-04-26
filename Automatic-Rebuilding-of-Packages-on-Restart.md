In order to automatically rebuild packages which are housed in the `elpaca-repos-directory` a custom build function can be added to a package's recipe:

```elisp
  (defun +elpaca/build-if-new (e)
    (setf (elpaca<-build-steps e)
          (if-let ((default-directory (elpaca<-build-dir e))
                   (main (ignore-errors (elpaca--main-file e)))
                   (compiled (expand-file-name (concat (file-name-base main) ".elc")))
                   ((file-newer-than-file-p main compiled)))
              (progn (elpaca--signal e "Rebuilding due to source changes")
                     (cl-set-difference elpaca-build-steps
                                        '(elpaca--clone elpaca--configure-remotes elpaca--checkout-ref)))
            (elpaca--build-steps nil (file-exists-p (elpaca<-build-dir e))
                                 (file-exists-p (elpaca<-repo-dir e)))))
    (elpaca--continue-build e))
```

e.g.

```elisp
(elpaca (doct :host github :repo "progfolio/doct" :build (:sub elpaca--clone +elpaca/build-if-new)))
```

The package will be rebuilt when Emacs is started and the source code is newer than the compiled elisp.

### Comments

FYI for me this has the property of causing an explicit `M-x elpaca-rebuild` to basically no-op, on the package that has this build step.  

I've not used it for a while now, since I got the feeling it also does not always rebuild. 

---meedstrom