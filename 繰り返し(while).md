<!-- (ctime 1329736276 cuser nil mtime 1329736295 muser nil) -->
Common LispにはEmacs Lispの様なwhileは存在しませんが、[[$$hs loop]]を使うか、必要ならば、簡単なマクロを書くことで実現できます。~%
また、ユーティリティ系のライブラリにも良く含まれています。
*** [[$$hs loop]]マクロで

```cl
(loop :while (not (zerop (random 10)))
      :do (princ "."))
;-> .....
;=> NIL
```
*** 自作

```cl
(defmacro while (test &body body)
  `(do ()
       ((not ,test))
     ,@body))

(while (not (zerop (random 10)))
  (princ "."))
;-> ............
;=> NIL
```

