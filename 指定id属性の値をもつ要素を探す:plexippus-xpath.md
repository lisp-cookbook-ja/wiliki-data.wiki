<!-- (ctime 1336648193 cuser nil mtime 1336648193 muser nil) -->
下記の例では、属性idの値が'x'の要素を探します。~%

ライブラリの導入方法

```cl
(ql:quickload :xpath)
```
XML文章構築

```cl
(defparameter *doc*
  (cxml:parse
   "<a xmlns='http://tips.lisp-users.org/common-lisp'><b>1</b><b id='x'>1</b><b id='y'>9</b><c>2</c></a>"
   (stp:make-builder)))
```

```cl
(xpath:with-namespaces (("x" (stp:namespace-uri (stp:document-element *doc*))))
  (dolist (e (xpath:all-nodes (xpath:evaluate "//x:b[@id='x']" *doc*)))
    (format t
            "~A[@id='~A'] => ~A~%"
            (stp:local-name e)
            (stp:attribute-value e "id")
            (stp:string-value e))))
;->  b[@id='x'] => 1
;
;=>  NIL
```

