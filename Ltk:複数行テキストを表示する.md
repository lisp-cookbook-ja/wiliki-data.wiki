<!-- (ctime 1619742194 cuser nil mtime 1619744757 muser nil) -->
* 複数行テキスト


```cl
;;; LTKで複数行テキスト表示

(ql:quickload :ltk)


;; パッケージの作成
(defpackage :ex4-17
  (:use :common-lisp
        :ltk)
  (:export :main))

(in-package :ex4-17)

(defun main ()
  (with-ltk ()
    (wm-title *tk* "複数行テキスト表示(message)")
    (minsize *tk* 600 500)

    (let* ((msg (make-instance
                 'message
                 :text "ああああああああああああああああああああああ日本語日本語日本語日本語感じaaaaaaaaaaaabbbbbbbbbcdefgいいいいいいいいいいいいいいいいいいいいいいいううううううううううううううううううええええええええええええええええええええおおおおおおおおおおおおおおおおおおおおっっっっっっっっっっっっっっっっっっっっっっっっっっっっっっっっっっ"
                 :width 1000
                 :background "#FFFFFF"))


           (b1 (make-instance
                'button
                :text "Close"
                :command (lambda ()
                           (format t "終了")
                           (setf *exit-mainloop* t)))))

      (pack msg
            :side :top
            :fill :x) ; fillを指定すると、Wiindowのハシをドラッグして伸ばしてもボタンが大きくなる。
      (pack b1
            :side :bottom
            :fill :x) ; fillを指定すると、Wiindowのハシをドラッグして伸ばしてもボタンが大きくなる。

      (configure msg
                 :anchor :w
                 )

      )))

(main)
```

