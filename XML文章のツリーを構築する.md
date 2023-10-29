<!-- (ctime 1363444849 cuser nil mtime 1363448569 muser nil) -->
XMLデータを処理する場合、[http://ja.wikipedia.org/wiki/Document_Object_Model DOM]のように木構造を作ってから処理する方法と、[http://ja.wikipedia.org/wiki/Simple_API_for_XML SAX]のようにイベント駆動型で処理する方法のふたつが主流ですが、ここでは木構造を作ってから処理する方法を紹介します。

# cxml-stp

STPは[http://ja.wikipedia.org/wiki/Extensible_Markup_Language#XML.E3.81.AE.E6.A7.8B.E6.96.87.E3.81.A8.E6.95.B4.E5.BD.A2.E5.BC.8FXML.E6.96.87.E6.9B.B8 well-formed XML]を処理するためのデータ構造とAPIの仕様です。[http://ja.wikipedia.org/wiki/Document_Object_Model DOM]の代わりとなるように考えて作られたもので、Common Lispからも扱いやすく設計されています。

[[CLiki:cxml-stp]]はこのSTPを実装したもので、XMLデータを処理するためのライブラリです。[http://www.cliki.net/cxml Closure XML]と組み合わせて使うように作られています。

- [[XML文章のツリーを構築する:cxml-stp]]

# XMLS

[[CLiki:xmls]]はS式指向のシンプルなXMLパーサです。スキーマを検証したり親切にエラーを報告してくれる機能はありませんが、小さくて高速です。

- [[XML文章のツリーを構築する:XMLS]]

