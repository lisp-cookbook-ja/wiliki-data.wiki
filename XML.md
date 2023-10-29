<!-- (ctime 1363449059 cuser nil mtime 1363452380 muser nil) -->
Common Lispの規格にはXMLの処理に関することは書かれていませんが、XMLのデータを処理するためのライブラリがいくつか存在します。

- [[XML:Closure XML]]
- [[XML:XMLS]]

# Closure XML

[http://common-lisp.net/project/cxml/ Closure XML]はCommon Lispで書かれたXMLパーサです。名前空間やスキーマの検証、DOM、SAXなどに対応しているほか、追加のライブラリによって、Relax NG、XPath、XSLT、DOMの代わりになるものとして考案されたSTPなどにも対応します。

# XMLS

[http://www.common-lisp.net/project/xmls/ XMLS]はS式指向のシンプルなXMLパーサです。スキーマを検証したり親切にエラーを報告してくれる機能はありませんが、小さくて高速です。 


