<!-- (ctime 1452526131 cuser nil mtime 1453044662 muser nil) -->
See : [[リストの各要素をカンマ区切りで出力する]]


```cl
(format t "~{~a~^,~}" '(1 2 3))
;-> 1,2,3
```

