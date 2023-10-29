<!-- (ctime 1227414501 cuser nil mtime 1227414501 muser nil) -->
[[$$tag 日付と時刻]]
# 時刻の表現からUniversal Timeを作成する
encode-universal-timeを使用する。
(encode-universal-time second minute hour date month year [time-zone])
という形式で呼び出すとUniversal Timeが取得できる

```cl
;; 2008/11/20 13:10:23
(encode-universal-time 23 10 13 20 11 2008 -9)
;=> 3436143023
```

