<!-- (ctime 1529825505 cuser nil mtime 1573371720 muser nil) -->
[[$$tag SLIME]]

Emacsに付属するcl-indent.elの機能を拡張した[[SLIME]]のcontribモジュールです。インデントのスタイルを定義でき、common-lisp-set-styleコマンドで切り替えられるようになっています。

----

[[$$toc]]

----

# 設定

slime-indentationを有効にするには、slime-setupにslime-indentationを指定します。


```cl
(slime-setup '(slime-fancy slime-indentation))
```

のようなEmacs Lispコードを評価するとロードされます。.emacsに書いておけば良いでしょう。

----

# スタイルの切り替え

common-lisp-set-styleコマンドを利用します。M-x common-lisp-set-styleすると


```cl
Specify Common Lisp indentation style: 
```

というプロンプトがEmacsのミニバッファに表示されるので、スタイルの名前を指定します。

----

# 定義済みのスタイル

:basic:
すべてのオプションをデフォルトに設定するスタイル。
:classic:
1995年当時のcl-indent.elをエミュレートするスタイル。[if](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm)のthen部とelse部のインデントがスペース2個分になり、[case](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm)の各clauseのbody部がkey部よりスペース2個分深くインデントされる。
:modern:
汎用的なスタイル。[glossary/lambda_list ラムダリスト](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm)のキーワードとキーワードパラメータを揃え、[loop](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm)のsubclauseのインデントをしない。
:sbcl:
[[Steel Bank Common Lisp]]のソースコードで使われているスタイル。modernスタイルをベースに、SBCL固有の構文への対応、タブによるインデントの禁止、78桁での折り返し、whitespace-modeによるタブと連続するスペースの可視化をする。

----

# インデント例

# ラムダリスト


```cl
;; basic
(lambda (x y &optional z
         &key a b
           c
         &rest rest)
  t)

;; modern, sbcl
(lambda (x y &optional z
             &key a b
                  c
             &rest rest)
  t)

;; classic
(lambda (x y &optional z
         &key a b
         c
         &rest rest)
  t)
```

# if


```cl
;; basic, modern, sbcl
(if (atom t)
    t
    nil)

;; classic
(if (atom t)
  t
  nil)
```

# case


```cl
;; basic, modern, sbcl
(case x
  ((1 3 5 7 9)
   :odd)
  ((0 2 4 6 8)
   :even))

;; classic
(case x
  ((1 3 5 7 9)
     :odd)
  ((0 2 4 6 8)
     :even))
```

# loop


```cl
;; basic, classic
(loop for i
        from 0
          below 10
      collect i)

;; modern, sbcl
(loop for i
      from 0
      below 10
      collect i)
```

----

# 参考資料

- [https://github.com/slime/slime/blob/master/contrib/slime-cl-indent.el slime-cl-indent.el]
- "[http://common-lisp.net/project/slime/doc/html/Loading-Contribs.html#Loading-Contribs 8.1 Loading Contrib Packages]" - [http://common-lisp.net/project/slime/doc/html/ SLIME User Manual]

