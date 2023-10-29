<!-- (ctime 1336734222 cuser nil mtime 1336734222 muser nil) -->
このページでは、[[CLiki:plexippus-xpath]]を組み合せる例を紹介しています

## ライブラリの導入方法

```cl
(ql:quickload :xpath)
```
XML文章構築

```cl
(defparameter *doc*
  (cxml:parse
   "<a><b><c>1</c></b></a>"
   (stp:make-builder)))
```
xpathで/a/b/cを探す

```cl
(stp:string-value (xpath:first-node (xpath:evaluate "/a/b/c" *doc*)))
;=>  "1"
```
xpathは使わず、cxml-stpパッケージの関数のみでの実現

```cl
(flet ((fc (name parent)
         (stp:find-child name parent :key #'stp:local-name :test #'string=)))
  (stp:string-value (fc "c" (fc "b" (fc "a" *doc*)))))
;=>  "1"
```

