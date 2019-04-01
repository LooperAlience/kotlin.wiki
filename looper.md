### App.looper[목차]
## ChLooper
* [App.looper()](https://github.com/ChelaFramework/kotlin/wiki/looper#applooper)
## ChItem
* [stop()](https://github.com/ChelaFramework/kotlin/wiki/looper#stop)
* [pause()](https://github.com/ChelaFramework/kotlin/wiki/looper#pause)
* [resume()](https://github.com/ChelaFramework/kotlin/wiki/looper#resume)
* [linear()](https://github.com/ChelaFramework/kotlin/wiki/looper#linear)
* [backIn()](https://github.com/ChelaFramework/kotlin/wiki/looper#backIn)
* [backOut()](https://github.com/ChelaFramework/kotlin/wiki/looper#backOut)
* [backInOut()](https://github.com/ChelaFramework/kotlin/wiki/looper#backInOut)
* [sineIn()](https://github.com/ChelaFramework/kotlin/wiki/looper#sineIn)
* [sineOut()](https://github.com/ChelaFramework/kotlin/wiki/looper#sineOut)
* [sineInOut()](https://github.com/ChelaFramework/kotlin/wiki/looper#sineInOut)
* [circleIn()](https://github.com/ChelaFramework/kotlin/wiki/looper#circleIn)
* [circleOut()](https://github.com/ChelaFramework/kotlin/wiki/looper#circleOut)
* [circleInOut()](https://github.com/ChelaFramework/kotlin/wiki/looper#circleInOut)
* [quadraticIn()](https://github.com/ChelaFramework/kotlin/wiki/looper#quadraticIn)
* [quadraticOut()](https://github.com/ChelaFramework/kotlin/wiki/looper#quadraticOut)
* [bounceOut()](https://github.com/ChelaFramework/kotlin/wiki/looper#bounceOut)

## ChLooper
### App.looper()
```kt
App.looper(block:ItemDSL.()->Unit):Sequence
```
* 메인 Thread에서 실행 처리
* time(Int) : 시간(밀리세컨, 1000 -> 1초)
* delay(Int) : 딜레이(밀리세컨, 1000 -> 1초)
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
```kt
//무한 루프 & 1초마다 실행해야 할때(isTurn) & 무한루프의 종료(stop) 
App.looper{
    time = 1000
    loop = -1
    block = {
        if(isStop) it.stop()
        if(it.isTurn){
           ///할일..
           renderSync()
        }
    }
}
```
```kt
looper{
    time = 350
    ended = {base.pop(this@Step1HD)}
    block = {
        Ch.prop.view.x(view, it.backIn(0.0, w))
    }
}
```

## ChItem(class)
* easing처리를 하는 클래스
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
* 실행 easing : linear
```kt
override fun resumeAnimation(it: ChItem) {
    y = it.linear(Ch.window.height.toDouble(), 0.0)
    alpha = it.linear(0.0, 1.0)
}
```

### backIn()
```kt
backIn(from: Double, to: Double): Double
```
* 실행 easing : backIn
```kt
override fun resumeAnimation(it: ChItem) {
    y = it.backIn(Ch.window.height.toDouble(), 0.0)
    alpha = it.backIn(0.0, 1.0)
}
```

### backOut()
```kt
backOut(from: Double, to: Double): Double
```
* 실행 easing : backOut
```kt
override fun resumeAnimation(it: ChItem) {
    y = it.backOut(Ch.window.height.toDouble(), 0.0)
    alpha = it.backOut(0.0, 1.0)
}
```

### backInOut()
```kt
backInOut(from: Double, to: Double): Double
```
* 실행 easing : backInOut
```kt
override fun resumeAnimation(it: ChItem) {
    y = it.backInOut(Ch.window.height.toDouble(), 0.0)
    alpha = it.backInOut(0.0, 1.0)
}
```

### sineIn()
```kt
sineIn(from: Double, to: Double): Double
```
* 실행 easing :  sineIn
```kt
override fun resumeAnimation(it: ChItem) {
    y = it.sineIn(Ch.window.height.toDouble(), 0.0)
    alpha = it.sineIn(0.0, 1.0)
}
```

### sineOut()
```kt
sineOut(from: Double, to: Double): Double
```
* 실행 easing : sineOut
```kt
override fun resumeAnimation(it: ChItem) {
    y = it.sineOut(Ch.window.height.toDouble(), 0.0)
    alpha = it.sineOut(0.0, 1.0)
}
```

### sineInOut()
```kt
sineInOut(from: Double, to: Double): Double
```
* 실행 easing : sineInOut
```kt
override fun resumeAnimation(it: ChItem) {
    y = it.sineInOut(Ch.window.height.toDouble(), 0.0)
    alpha = it.sineInOut(0.0, 1.0)
}
```

### circleIn()
```kt
circleIn(from: Double, to: Double): Double
```
* 실행 easing : circleIn
```kt
override fun resumeAnimation(it: ChItem) {
    y = it.circleIn(Ch.window.height.toDouble(), 0.0)
    alpha = it.circleIn(0.0, 1.0)
}
```

### circleOut()
```kt
circleOut(from: Double, to: Double): Double
```
* 실행 easing : circleOut
```kt
override fun resumeAnimation(it: ChItem) {
    y = it.circleOut(Ch.window.height.toDouble(), 0.0)
    alpha = it.circleOut(0.0, 1.0)
}
```

### circleInOut()
```kt
circleInOut(from: Double, to: Double): Double
```
* 실행 easing : circleInOut
```kt
override fun resumeAnimation(it: ChItem) {
    y = it.circleInOut(Ch.window.height.toDouble(), 0.0)
    alpha = it.circleInOut(0.0, 1.0)
}
```

### quadraticIn()
```kt
quadraticIn(from: Double, to: Double): Double
```
* 실행 easing : quadraticIn
```kt
override fun resumeAnimation(it: ChItem) {
    y = it.quadraticIn(Ch.window.height.toDouble(), 0.0)
    alpha = it.quadraticIn(0.0, 1.0)
}
```

### quadraticOut()
```kt
quadraticOut(from: Double, to: Double): Double
```
* 실행 easing : quadraticOut
```kt
override fun resumeAnimation(it: ChItem) {
    y = it.quadraticOut(Ch.window.height.toDouble(), 0.0)
    alpha = it.quadraticOut(0.0, 1.0)
}
```

### bounceOut()
```kt
linear(from: Double, to: Double): Double
```
* 실행 easing : bounceOut
```kt
override fun resumeAnimation(it: ChItem) {
    y = it.bounceOut(Ch.window.height.toDouble(), 0.0)
    alpha = it.bounceOut(0.0, 1.0)
}
```

