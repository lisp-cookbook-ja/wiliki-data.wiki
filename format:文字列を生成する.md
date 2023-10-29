<!-- (ctime 1297574995 cuser nil mtime 1297574995 muser nil) -->
第2引数にNILを与えることにより、出力を文字列として取り出すことが可能です。

```cl
(format nil "~A" "こんにちは")
;=> "こんにちは"
```
上記は大体下記のように書いたことと同じになります

```cl
(with-output-to-string (out)
  (format out "~A" "こんにちは"))
;=> "こんにちは"
```

