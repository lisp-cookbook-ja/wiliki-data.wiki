<!-- (ctime 1337645974 cuser nil mtime 1337646000 muser nil) -->
[remove](http://www.lispworks.com/reference/HyperSpec/Body/f_rm_rm.htm)を使うのが直感的かと思いますが、[mapcan](http://www.lispworks.com/reference/HyperSpec/Body/f_mapc_.htm) を使うという方法もあります。


```cl
(remove nil (list 1 2 3 nil 4 5 6 nil 7 8 9 nil))
;=>  (1 2 3 4 5 6 7 8 9)
```


```cl
(mapcan (lambda (e)
          (and e (list e)))
        (list 1 2 3 nil 4 5 6 nil 7 8 9 nil))
;=>  (1 2 3 4 5 6 7 8 9)
```

## 関連
[[一致する要素を全て取り除く]]

