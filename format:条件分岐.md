<!-- (ctime 1297853071 cuser nil mtime 1297853071 muser nil) -->
~~:[XXX~;YYY~] を使うことにより出力に条件分岐を利用することが可能です。~%
引数が nil ならば XXX が、それ以外ならば YYY が出力されます。


```cl
(format nil "Toggle ~:[OFF~;ON~]" nil)
;=> "Toggle OFF"

(format nil "Toggle ~:[OFF~;ON~]" t)
;=> "Toggle ON"
```

