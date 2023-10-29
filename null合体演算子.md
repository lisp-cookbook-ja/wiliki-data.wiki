<!-- (ctime 1336345762 cuser nil mtime 1336345782 muser nil) -->
C#でいう[http://msdn.microsoft.com/ja-jp/library/ms173224.aspx null合体演算子]のようなものは、lisp系言語では古くから[or](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm)として良く使われていました。

```cl
(or a b)
```
上記の場合、aがnilであれば、bの値が使われ、aが非nilであれば、aの値が返ります。

