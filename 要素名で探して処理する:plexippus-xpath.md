<!-- (ctime 1336642678 cuser nil mtime 1336642678 muser nil) -->
ライブラリ導入

```cl
(ql:quickload :xpath)
```

XML文章構築

```cl
(defparameter *doc*
  (cxml:parse
   "<a xmlns='http://tips.lisp-users.org/common-lisp'><b>1</b><b>1</b><b>9</b><c>2</c></a>"
   (stp:make-builder)))
```


```cl
(xpath:with-namespaces (("x" (stp:namespace-uri (stp:document-element *doc*))))
  (dolist (e (xpath:all-nodes (xpath:evaluate "//x:b" *doc*)))
    (format t
            "~A => ~A~%"
            (xpath-protocol:local-name e) (xpath:string-value e))))
;>>  b => 1
;>>  b => 1
;>>  b => 9
;>>
;=>  NIL
```

