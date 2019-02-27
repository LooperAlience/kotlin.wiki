### Thread[목차]
## Ch.thread
* [Ch.thread.flushAll()](https://github.com/ChelaFramework/kotlin/wiki/thread#chthreadflushAll)
* [Ch.thread.isMain()](https://github.com/ChelaFramework/kotlin/wiki/thread#chthreadisMain)
* [Ch.thread.que()](https://github.com/ChelaFramework/kotlin/wiki/thread#chthreadque)
* [Ch.thread.pool()](https://github.com/ChelaFramework/kotlin/wiki/thread#chthreadpool)
* [Ch.thread.main()](https://github.com/ChelaFramework/kotlin/wiki/thread#chthreadmain)
* [Ch.thread.mainCancel()](https://github.com/ChelaFramework/kotlin/wiki/thread#chthreadmainCancel)
* [Ch.thread.msg()](https://github.com/ChelaFramework/kotlin/wiki/thread#chthreadmsg)
* [Ch.thread.msgCancel()](https://github.com/ChelaFramework/kotlin/wiki/thread#chthreadmsgCancel)


## Ch.thread
* thread 관리

### Ch.thread.flushAll()
```kt
Ch.thread.flushAll()
```
* 대기중인 작업은 취소시키고, 이미 running인 작업도 가능하면 중단시킨다.


### Ch.thread.isMain()
```kt
Ch.thread.isMain(): Boolean
```
* Thread가 Main인지 여부를 리턴


### Ch.thread.que()
```kt
Ch.thread.que(task: Runnable)
```
* 
