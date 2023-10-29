<!-- (ctime 1227424335 cuser nil mtime 1431159651 muser nil) -->
[[インターネットサービス]] [[drakma]] [[ライブラリ]]
# 特定のURLからドキュメントを抽出する
[[CLiki:drakma]]を利用

```cl
(drakma:http-request "http://tips.lisp-users.org/common-lisp")
;=> "<!DOCTYPE HTML PUBLIC \"-//W3C//DTD HTML 4.01 Transitional//EN\"
       \"http://www.w3.org/TR/html4/loose.dtd\">
..."
```

