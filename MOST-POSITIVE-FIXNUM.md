<!-- (ctime 1529822476 cuser nil mtime 1529822476 muser nil) -->
[[$$tag 定数 制限]]

[most-positive-fixnum](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm)は[g:fixnum](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm)の中で一番大きな値です。2^15 - 1と[array-dimension-limit](http://www.lispworks.com/reference/HyperSpec/Body/03_da.htm)以上でなければならず、定数なので変更することもできません。

||プラットフォーム||リミット||
||[[LispWorks]] 6.0.1 32-bit||2^29 - 1 = 536870911||
||[[Clozure CL]] 1.7 64-bit||2^60 - 1 = 1152921504606846975||

