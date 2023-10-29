<!-- (ctime 1230694363 cuser nil mtime 1230694363 muser nil) -->
[[$$tag スレッド scl]]

# スレッドを生成する:ScineerCL

# Scineer CLでの例

Scineer CLでは主にMPパッケージにまとめられています。

```cl
(defpackage :thread-test
  (:use :cl :portable-threads))
(in-package :thread-test)

(progn
  (print "Test start")
  
  (let ((p (mp:make-process 
            (lambda ()
              (print "Start thread" #.*standard-output*)
              (sleep 3)
              (print "End thread" #.*standard-output*))
            :name "test")))

    (print "Waiting for the thread to complete")
    (mp:process-wait "wait" (lambda () (not (mp:process-alive-p p))))

    (print "Test compleated")))

;-> "Test start" 
;   "Start thread" 
;   "Waiting for the thread to complete" 
;   "End thread" 
;   "Test compleated"
;=> "Test compleated"

```

