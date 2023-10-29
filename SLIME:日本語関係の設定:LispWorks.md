<!-- (ctime 1229489628 cuser nil mtime 1229489727 muser nil) -->
[[$$tag SLIME]]

# SLIME:日本語関係の設定:LispWorks

最新のCVS版SLIMEでは、UTF-8に設定することによりSLIMEでも日本語を扱うことが可能です。
- [[CLiki:flexi-streams]]
が必要です。

*** 処理系側(SWANK側)の設定


```cl
(lw:set-default-character-element-type 'lw:simple-char)
(setq STREAM::*DEFAULT-EXTERNAL-FORMAT* '(:utf-8 :eol-style :lf))
```

*** SLIME側の設定

```cl
(setq slime-net-coding-system 'utf-8-unix)
```

*** 注意点
LispWorksの試用版では、Emacs内から起動できないので、SWANKを別起動して、slime-connectで接続する利用形態になります。

# 参考
- [http://common-lisp.net/pipermail/slime-devel/2008-September/015580.html slime-devel:UTF-8 support for slime in Lispworks back end]



