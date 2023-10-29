<!-- (ctime 1227414826 cuser nil mtime 1231835076 muser nil) -->
[[日付と時刻]] [[metatilities]] [[net-telent-date]] [[local-time]]
# 文字列の日付をUniversal Timeに変換する
パーズするライブラリが様々存在するので利用できます。

[[CLiki:Metatilities]]

```cl
(metatilities:parse-date-and-time "Saturday, November 22, 2008")
;=> 3436268400
```

[[CLiki:net-telent-date]]

```cl
(date:parse-time "Mon, 04 Jun 2001 17:16:05")
;=> 3200631365

(date:parse-time "Mon, 04 Jun 2001")
;=> 3200569200

(date:parse-time "1999/12/31")
;=> 3155554800
```

[[CLiki:local-time]]

```cl
;; ISO 8601形式
(local-time:parse-timestring "1985-04-12T23:20:50.52Z")
;=> @1985-04-12T23:20:50.520000Z
```

