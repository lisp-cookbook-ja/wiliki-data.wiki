<!-- (ctime 1291650200 cuser nil mtime 1291650200 muser nil) -->
[[$$tag 関数]]

# &optionalや&keyで引数が指定されて呼び出されたか調べる

lambda-listでは以下のようにして調べることができます


```cl
(defun hoge (&key (keyword nil keyword-specified-p)) 
  (print (list keyword keyword-specified-p)))
(hoge) ; => (NIL NIL)
(hoge :aaa nil) ; => (NIL T)

(defun fuga (&optional (arg nil arg-specified-p)
  (print (list arg arg-specified-p)))
(fuga) ; => (NIL NIL)
(fuga nil) ; => (NIL T)
```

