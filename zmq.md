## Recipe

zmq will [download a binary](https://github.com/nnicandro/emacs-zmq/blob/fe856c43286674aa6770d95a81d915363f5df399/zmq.el#L623-L653) from Github upon first installation when the Emacs module isn't found on disk and when a precompiled binary is available. Many corporate security monitoring systems will flag this as suspicious malware behavior, in such a case, you'll have to compile the module yourself during installation.

```elisp
(use-package zmq
  :ensure (zmq :build
               (:after
                elpaca-build-link
                (lambda (e)
                  (elpaca-note e "Buildng ZMQ module")
                  (let ((default-directory (elpaca<-build-dir e))
                        (emacs (elpaca--emacs-path)))
                    (elpaca--make-process e
                      :name "build-zmq-module"
                      :command (list "make" "-e" (when emacs (concat "EMACS=" emacs)))
                      :sentinel (lambda (process event)
                                  (let* ((e (process-get process :elpaca))
                                         (finished (equal event "finished\n")))
                                    (elpaca--propertize-subprocess process)
                                    (if finished
                                        (elpaca-note e "ZMQ module compiled")
                                      (elpaca--fail
                                       e
                                       (concat "ZMQ module compilation failure: " (string-trim event))))
                                    (elpaca-continue e)))))))))
```