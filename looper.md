### App.looper[목차]
## ChLooper
* [App.looper()](https://github.com/ChelaFramework/kotlin/wiki/looper#applooper)

## ChLooper
### App.looper()
```kt
App.looper(block:ItemDSL.()->Unit):Sequence
```
* 메인 Thread에서 실행 처리
* time(Int) : 시간(밀리세컨, 1000이 1초)
* delay(Int) : 딜레이(밀리세컨, 1000이 1초)
* loop(Int) : 반복(개)
* block((ChItem)->Unit)) : 실행할 내용
* ended((ChItem)->Unit)) : 종료후 실행할 내용
* isInfinity(Boolean) : 계속 루프하는지 여부
* Return값 : Sequence(연산자 +나 next 메서드로 여러 개의 looper를 이을 수 있음. looper가 종료 후 다음 looper가 실행됨)
```kt
App.looper{
    time = 500
    block = {
        vm.resumeAnimation(it) //it은 ChItem
        renderSync()
    }
} + {
    time = 700
    ended = {App.router.unlockPush()}
    block = {
        vm.title.resumeAnimation(it) //it은 ChItem
        renderSync()
    }
}
```

## ChItem(class)
### stop()
```kt
stop()
```
* 실행을 멈춤

### pause()
```kt
stop()
```
* 실행 일시정지함

### resume()
```kt
stop()
```
* 실행 일시정지를 취소

### linear()
```kt
linear(from: Double, to: Double): Double
```
* 실행 ease linear
```kt
override fun resumeAnimation(it: ChItem) {
    y = it.linear(Ch.window.height.toDouble(), 0.0)
    alpha = it.linear(0.0, 1.0)
}
```

