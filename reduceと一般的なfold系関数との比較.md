<!-- (ctime 1331810349 cuser nil mtime 1335996460 muser nil) -->
[[早見表]]

### [reduce](http://www.lispworks.com/reference/HyperSpec/Body/f_reduce.htm)と Scheme(srfi/R6RS)のfold系関数との比較

```cl
;;; (fold-left op 'z '(a b c d))
(reduce op '(a b c d) :initial-value 'z)

;;; (fold-right 'z '(a b c d))
(reduce op '(a b c d) :initial-value 'z :from-end T)

;;; srfi 1: (fold op 'z '(a b c d))
(reduce (lambda (x y) (op y x)) '(a b c d) :initial-value 'z)
```

#### consと組み合せた場合

```cl
(reduce #'cons '(a b c d) :initial-value 'z)
;=>  ((((Z . A) . B) . C) . D)

(reduce #'cons '(a b c d) :initial-value 'z :from-end T)
;=>  (A B C D . Z)

(reduce (lambda (x y) (cons y x)) '(a b c d) :initial-value 'z)
;=>  (D C B A . Z)
```

#### その他の違い
[reduce](http://www.lispworks.com/reference/HyperSpec/Body/f_reduce.htm) は[sequence](http://www.lispworks.com/reference/HyperSpec/Body/t_seq.htm)全般で利用できる

```cl
(reduce (lambda (x y) (cons y x)) "abcd" :initial-value '#\z)
;=>  (#\d #\c #\b #\a . #\z)
```
[reduce](http://www.lispworks.com/reference/HyperSpec/Body/f_reduce.htm) は [sequence](http://www.lispworks.com/reference/HyperSpec/Body/t_seq.htm) を一つしか取れないが、schemeのfoldは複数取ることが可能

```cl
(fold-right cons* '() '(1 2 3 4) '(a b c d))
;=>  (1 a 2 b 3 c 4 d)
```

