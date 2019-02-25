### router[목차]
## Ch.router()
* [Ch.router()](https://github.com/ChelaFramework/kotlin/wiki/router#chrouter)
* [restore()](https://github.com/ChelaFramework/kotlin/wiki/router#restore)


## router(class)
### Ch.router(private val base: ChHolderBase<T>):ChRouter<T>
```kt
Ch.router(private val base: ChHolderBase<T>
```
* Hoder들의 router처리기
* [생성자]
```kt
val framentBase = Ch.fragmentBase()
val routerf = Ch.router(framentBase)

var groupBase = Ch.groupBase()
val router = Ch.router(groupBase)
```

### restore()
```kt
restore()
```
* Hoder 복원
```kt
router.restore()
```

### unlockPush()
```kt
unlockPush()
```
* pushLock을 false로
* push 메소드를 사용할 때 isAutoUnlock를 false로 한 경우 unlockPush를 하지 않는 이상 push가 실행되지 않는다.
```kt
App.router.unlockPush()
```

### unlockPop()
```kt
unlockPop()
```
* popLock을 false로
* pop 메소드를 사용할 때 isAutoUnlock를 false로 한 경우 unlockPop를 하지 않는 이상 pop가 실행되지 않는다.
```kt
App.router.unlockPop()
```

### push()
```kt
push(holder: ChHolder<T>, isAutoUnlock:Boolean = true)
```
* router에 holder를 push하고 holder를 Resume 시킴

```kt
object Main : ChHolder<View>(){
    private val main = MainVM
    override fun create(base: ChHolderBase<View>): View{
        if(base !is ChGroupBase) throw Exception("invalid base:$base")
        return Ch.scanner.scan(this, base.inflate(R.layout.main)).render()
    }
}
```
```kt
App.router.push(Main, false)
```


