<!-- (ctime 1230117851 cuser nil mtime 1230190336 muser nil) -->
[関数](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm)

# QUOTEとFUNCTIONを使い分ける

関数を引数として渡す書法では、[function](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm)(#')や[quote](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm)(')が使われますが、使われる状況によって意味合いが変ってくることがあります。

*** 局所関数と大域関数
[quote](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm)では、大域の関数を参照([symbol-function](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm)の値と同じ)しますが、[function](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm)ではもっとも内側のスコープの関数を参照します。

```cl
(defun foo (&rest args)
  (format nil "global foo!!! => ~{~A~^ ~}" args))

(defun bar ()
  (flet ((foo (&rest args)
           (format nil "local foo!!! => ~{~A~^ ~}" args)))
    (list 
     (apply #'foo '(1 2 3))
     (apply 'foo '(1 2 3)))))

(bar)
;=> ("local foo!!! => 1 2 3" "global foo!!! => 1 2 3")
```

*** もう少し詳しい説明
- [[QUOTEとFUNCTIONを使い分ける:もう少し詳しい説明]]

