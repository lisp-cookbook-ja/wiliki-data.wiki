<!-- (ctime 1336641072 cuser nil mtime 1336642601 muser nil) -->
XML文章構築

```cl
(defparameter *doc*
  (cxml:parse
   "<a xmlns='http://tips.lisp-users.org/common-lisp'><b>1</b><b>1</b><b>9</b><c>2</c></a>"
   (stp:make-builder)))
```

stp:filter-recursivelyで該当する要素をリストに抜き出してからリスト処理

```cl
(let ((elts (stp:filter-recursively (lambda (c)
                                      (and (typep c 'stp:element)
                                           (string= "b" (stp:local-name c))))
                                    *doc* )))
  (dolist (e elts)
    (format t
            "~A => ~A~%"
            (stp:local-name e) (stp:string-value e))))
;->  b => 1
;    b => 1
;    b => 9
;
;=>  NIL
```
stp:of-nameを利用した場合((typep c 'stp:element)(string= "b" (stp:local-name c))を一つにまとめたもの)

```cl
(let* ((ns (stp:namespace-uri (stp:document-element *doc*)))
       (elts (stp:filter-recursively (stp:of-name "b" ns) *doc* )))
  (dolist (e elts)
    (format t
            "~A => ~A~%"
            (stp:local-name e) (stp:string-value e))))
;->  b => 1
;    b => 1
;    b => 9
;
;=>  NIL
```
stp:do-recursivelyで、リストにはまとめず、再帰的に処理

```cl
(stp:do-recursively (e *doc*)
  (when (and (typep e 'stp:element)
             (string= "b" (stp:local-name e)))
    (format t
            "~A => ~A~%"
            (stp:local-name e) (stp:string-value e))))
;->  b => 1
;    b => 1
;    b => 9
;
;=>  NIL
```

