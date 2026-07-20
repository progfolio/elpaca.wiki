## Recipe

zmq will [download a binary](https://github.com/nnicandro/emacs-zmq/blob/fe856c43286674aa6770d95a81d915363f5df399/zmq.el#L623-L653) from Github upon first installation when the Emacs module isn't found on disk and when a precompiled binary is available. Many corporate security monitoring systems will flag this as suspicious malware behavior, in such a case, you'll have to compile the module yourself during installation.

```elisp
(elpaca-defscript zmq-build-module (:type system :dir build)
  ("make"))

(use-package zmq
  :ensure (zmq :build
               (:after
                elpaca-build-link
                zmq-build-module)))
```