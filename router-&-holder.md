### ChRouter[목차]
## Ch.router()
* [Ch.router()](https://github.com/ChelaFramework/kotlin/wiki/router#chrouter)
* [restore()](https://github.com/ChelaFramework/kotlin/wiki/router#restore)
* [unlockPush()](https://github.com/ChelaFramework/kotlin/wiki/router#unlockPush)
* [unlockPop()](https://github.com/ChelaFramework/kotlin/wiki/router#unlockPop)
* [push()](https://github.com/ChelaFramework/kotlin/wiki/router#push)
* [pop()](https://github.com/ChelaFramework/kotlin/wiki/router#pop)
* [jump()](https://github.com/ChelaFramework/kotlin/wiki/router#jump)


## ChRouter\<T\>(class)
### Ch.router(private val base: ChHolderBase\<T\>):ChRouter\<T\>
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
* router에 타겟 holder를 push한다(보이게 한다) 
* 타겟 holder를 Resume 시키고, 원래 있던 holder는 pause시킴
* isAutoUnlock이 false이면 unlockPush를 하지 않는 이상 push가 실행되지 않는다.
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


### pop()
```kt
pop(isAutoUnlock:Boolean = true):Int
```
* router에 holder를 pop함(맨 위에 있는 holder를 사라지게 함) 
* 보여질 holder는 Resume 시킴
* isAutoUnlock이 false이면 unlockPop를 하지 않는 이상 pop이 실행되지 않는다.
```kt
router.pop()
```

### jump()
```kt
jump(holder: ChHolder<T>)
```
* router에 holder를 jump함(타겟 holder이 보일 때까지 나머지 holder를 사라지게 함(pop함))
```kt
router.jump(holder)
```



## ChHolder(abstract class)
### Ch.router(private val base: ChHolderBase<T>):ChRouter<T>
```kt
Ch.router(private val base: ChHolderBase<T>
```
* 뷰를 가지고 있는 대상
* 추상 클래스 : ChHolder\<ViewType\>을 상속해서 구현한다.
```kt
object Step1FHD:ChHolder<ChFragmentInfo>(){
    val info = ChFragmentInfo(
        fragment = F1()
    )
    override fun create(base: ChHolderBase<ChFragmentInfo>): ChFragmentInfo  = info
    override fun push(base: ChHolderBase<ChFragmentInfo>, isRestore:Boolean){
        with(info.fragment) {
            view?.findViewById<TextView>(R.id.textView)?.let {
                with(Ch.prop){
                    view.background(it, "#aaffaa")
                    text.text(it, "fragment2")
                    event.click(it, View.OnClickListener {
                        startActivity(Intent(context, Hika::class.java))
                    })
                }
            }
        }
    }
}
```
```kt
abstract class Scene: ChHolder<View>(){
    private var inflater: LayoutInflater? = null
    private var scan:ChScanned? = null
    override fun create(base: ChHolderBase<View>):View{
        if(base !is ChGroupBase) throw Exception("")
        vmInit()
        if(base.inflater != inflater) {
            inflater = base.inflater
            val view = base.inflate(layout())
            scan?.let{it.view = view} ?: run{scan = Ch.scanner.scan(this, view)}
        }
        return scan!!.render()
    }
    fun render() = scan?.render()
    fun renderSync() = scan?.renderSync()
    fun alert(msg:String) = AppVM.alert(msg, scan!!)
    abstract fun layout():Int
    abstract fun vmInit()
}
```