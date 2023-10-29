<!-- (ctime 1507662958 cuser nil mtime 1507662958 muser nil) -->
[[$$tag リスト]]

[and](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm) マクロや [or](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm) マクロは引数の一部を評価した段階で値が確定する場合、それ以降の引数の評価を打ち切ります。例えば [and](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm) マクロで最初の引数が偽だった場合、それ以降の引数の値に関わらず結果は偽となるので、そこで評価が打ち切られます。


```cl
;; 第二引数以降は評価されない。
(and nil nil t)
```

[and](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm) / [or](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm) はマクロであるので、 [apply](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm) を使ってリストに対して適用することはできません。


```cl
;; エラー
(apply #'and '(nil nil t))
```

リストなどのシーケンスに対する and / or を取るには、 [every](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm)、[some](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm)、[notevery](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm)、[notany](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm) などを使う方法があります。

```cl
; (or nil nil t) に相当
(some #'identity '(nil nil t))  
(notevery #'null '(nil nil t))

; (and nil nil t) に相当
(every #'identity '(nil nil t))
(notany #'null '(nil nil t))
```
ただし、マクロ版と違い、すべての引数が評価されてしまうことに注意が必要です。

