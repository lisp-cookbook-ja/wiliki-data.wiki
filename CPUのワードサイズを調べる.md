<!-- (ctime 1230404121 cuser nil mtime 1230404181 muser nil) -->
[[プラットフォーム固有の情報]]

# CPUのワードサイズを調べる

CPUのワードサイズを調べる確実な方法はありませんが、 [machine-type](http://www.lispworks.com/reference/HyperSpec/Body/f_mach_t.htm) にて主にアーキテクチャの情報、 [machine-version](http://www.lispworks.com/reference/HyperSpec/Body/f_mach_v.htm) でプロセッサ等のバージョンの情報を得られますので、これからマシンのアーキテクチャを割り出し判断することも可能でしょう。
また、多くの処理系では、アーキテクチャを*features*に格納していますので、これから判断する材料を得ることも可能でしょう。

[machine-version](http://www.lispworks.com/reference/HyperSpec/Body/f_mach_v.htm)で確認

```cl
(machine-version)
;=> "AMD64"                                           ;Scineer CL
;=> "Intel(R) Core(TM)2 CPU          6600  @ 2.40GHz" ;SBCL
;=> "X86_64"                                          ;CLISP

;; AMD64アーキテクチャなので64bit
```
[machine-type](http://www.lispworks.com/reference/HyperSpec/Body/f_mach_t.htm)で確認

```cl
(machine-type)
;=> "X86_64" ;clisp
;=> "X86-64" ;sbcl
;=> "AMD64"  ;scl

;; AMD64アーキテクチャなので64bit
```
*features*で確認

```cl
;; SBCL
(find :x86-64 *features*)
;=> :X86-64
```
また、確実ではありませんが、fixnumのサイズから推し量る方法も考えられるでしょう

```cl
(integer-length most-positive-fixnum)
;=> 60 ;60bit以上の可能性が高い
```

