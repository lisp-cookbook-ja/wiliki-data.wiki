<!-- (ctime 1292947409 cuser nil mtime 1292947883 muser nil) -->
[[$$tag Hunchentoot Webサーバ]]

acceptorクラスのインスタンスを作り、startを呼ぶことで、ウェブサーバとしての動作を開始します。


```cl
;; ポート80のacceptor
(defvar *port80-acceptor* (make-instance 'hunchentoot:acceptor))

;; ポート8080のacceptor
(defvar *port8080-acceptor* (make-instance 'hunchentoot:acceptor :port 8080))

;; ポート80への接続の受付を開始する
(hunchentoot:start *port80-acceptor*)

;; ポート8080への接続の受付を開始する
(hunchentoot:start *port8080-acceptor*)
```

このように、複数のポートへの接続を、同時に受け持たせることもできます。

