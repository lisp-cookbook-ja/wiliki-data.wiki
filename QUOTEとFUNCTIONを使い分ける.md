<!-- (ctime 1230117851 cuser nil mtime 1230190336 muser nil) -->
[[$$hs 関数]]

# QUOTEとFUNCTIONを使い分ける

関数を引数として渡す書法では、[[$$hs function]](#')や[[$$hs quote]](')が使われますが、使われる状況によって意味合いが変ってくることがあります。

*** 局所関数と大域関数
[[$$hs quote]]では、大域の関数を参照([[$$hs symbol-function]]の値と同じ)しますが、[[$$hs function]]ではもっとも内側のスコープの関数を参照します。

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

