<!-- (ctime 1230782977 cuser nil mtime 1230783022 muser nil) -->
[[$$tag インターネットサービス]]
# 簡単なDNSルックアップ
ネットワーク周りについては、ANSI Common Lispの仕様では規定されていませんので処理系依存になります。
ここでは、処理系依存を吸収するパッケージである[[CLiki:usocket]]を利用しています。


```cl
;; ※exportされていない
(usocket::get-host-by-name "tips.lisp-users.org") 
;=> #(67 205 51 34)
```
[[$$tag ライブラリ usocket]]

