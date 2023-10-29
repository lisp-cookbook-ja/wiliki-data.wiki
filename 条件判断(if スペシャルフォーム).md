<!-- (ctime 1228888390 cuser nil mtime 1228888391 muser nil) -->
[[$$tag 制御構造]]
# 条件判断(if :スペシャルフォーム)
if文は条件式を評価し結果が真であればthen部を実行し、真でなければelseで指定した式を実行します。構文と例を以下に示します。

```cl
■構文
(if 条件式 [then] [else])
```

```cl
■例
(if (= a 0)
    (format t "a is zero.")
    (if (< a 0)
        (format t "a is negative.")
        (format t "a = ~A" a)))
```

