<!-- (ctime 1227690765 cuser nil mtime 1313407762 muser nil) -->
[[文字列]] [[cl-ppcre]] [[ライブラリ]]
# 文字列の中に「hoge」が含まれている場合、その開始位置を知るには
文字列はシーケンスですので、[search](http://www.lispworks.com/reference/HyperSpec/Body/f_search.htm)が利用できます。

```cl
(search seq-s seq)
以下の指定ができます。
:from-end bool
:test function
:test-not function
:start1 position
:start2 position
:end1 position
:end2 position
:key function
```

```cl
(search "hoge" "foo bar hoge hage huge hege")
;=>8
```
[[CLiki:CL-PPCRE]]を利用した例

```cl
scan書式
(scan regex target-string &key start end)
 => match-start, match-end, reg-starts, reg-ends
```

```cl
(ppcre:scan "(はちべえ)" "すけさんかくさんはちべえやしち")
;=> 8    ;マッチ開始位置
;   12   ;マッチ終了位置
;   #(8) ;マッチレジスタ開始位置 FIXME
;   #(12);マッチレジスタ終了位置 
```


