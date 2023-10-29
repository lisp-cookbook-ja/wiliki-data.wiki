<!-- (ctime 1227414467 cuser nil mtime 1227414468 muser nil) -->
[[$$tag 日付と時刻]]
# 現在の時刻(Universal Time)を取得する
get-universal-timeで取得できる

```cl
(get-universal-time)
;=> 3436143023
```
通常は、decode-universal-timeで取得した時刻を変換して利用する

```cl
(decode-universal-time 3436143023)
;=> 23
    10
    13
    20
    11
    2008
    3
    NIL
    -9
```
decode-universal-timeは9つの[[多値]]で
second, minute, hour, date, month, year, day, daylight-p, zone
を返す

