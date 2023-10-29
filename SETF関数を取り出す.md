<!-- (ctime 1233974927 cuser nil mtime 1233975138 muser nil) -->
[[関数]]

[setf](http://www.lispworks.com/reference/HyperSpec/Body/a_setf.htm)は汎変数を扱い、読み出されてくる場所(読み出す関数)に応じて関数を設定することが可能です。

通常関数は、関数名のシンボルに束縛されていますので、[symbol-function](http://www.lispworks.com/reference/HyperSpec/Body/f_symb_1.htm)にて関数オブジェクトを取り出すことが可能ですが、対象は名前の通りシンボルのみですので、[setf](http://www.lispworks.com/reference/HyperSpec/Body/a_setf.htm)の場合は、[fdefinition](http://www.lispworks.com/reference/HyperSpec/Body/f_fdefin.htm)を利用します。

[fdefinition](http://www.lispworks.com/reference/HyperSpec/Body/f_fdefin.htm)は、シンボルも取り扱うことが可能です。

```cl
(setf (fdefinition 'set-car)
      (fdefinition '(setf car)))

(let ((list (list 1 2 3 4)))
  (set-car 'foo list)
  list)

;=> (FOO 2 3 4)
```

また、(function (setf 名前))もしくは#'(setf 名前)という形で直接利用することも可能です。

```cl
(let ((list (list 1 2 3 4)))
  (funcall #'(setf car) 'foo list)
  list)

;=> (FOO 2 3 4)
```

## 議論

