### window[목차]
## Ch.window
* [Ch.window.topOffset()](https://github.com/ChelaFramework/kotlin/wiki/view-window#chwindowtopOffset)
* [Ch.window.fullOn()](https://github.com/ChelaFramework/kotlin/wiki/view-window#chwindowfullOn)
* [Ch.window.fullOff()](https://github.com/ChelaFramework/kotlin/wiki/view-window#chwindowfullOff)
* [Ch.window.screenOn()](https://github.com/ChelaFramework/kotlin/wiki/view-window#chwindowscreenOn)
* [Ch.window.screenOff()](https://github.com/ChelaFramework/kotlin/wiki/view-window#chwindowscreenOff)
* [Ch.window.noTitleBar()](https://github.com/ChelaFramework/kotlin/wiki/view-window#chwindownoTitleBar)
* [Ch.window.landscape()](https://github.com/ChelaFramework/kotlin/wiki/view-window#chwindowlandscape)
* [Ch.window.landscapeSensor()](https://github.com/ChelaFramework/kotlin/wiki/view-window#chwindowlandscapeSensor)
* [Ch.window.landscapeReverse()](https://github.com/ChelaFramework/kotlin/wiki/view-window#chwindowlandscapeReverse)
* [Ch.window.portrait()](https://github.com/ChelaFramework/kotlin/wiki/view-window#chwindowportrait)
* [Ch.window.portraitSensor()](https://github.com/ChelaFramework/kotlin/wiki/view-window#chwindowportraitSensor)
* [Ch.window.portraitReverse()](https://github.com/ChelaFramework/kotlin/wiki/view-window#chwindowportraitReverse)
* [Ch.window.toast()](https://github.com/ChelaFramework/kotlin/wiki/view-window#chwindowtoast)

## Ch.window
* 화면에 대한 처리들 모음

### Ch.window.topOffset()
```kt
Ch.window.topOffset(view:View)
```
* View의 topOffset을 얻음

### Ch.window.topOffset()
```kt
Ch.window.topOffset(act:AppCompatActivity)
```
* Activity의 topOffset을 얻음

### Ch.window.fullOn()
```kt
Ch.window.fullOn(act:AppCompatActivity)
```
* 액티비티를 상태표시줄 등을 숨긴 풀 스크린 사이즈로 보이게 한다.
* 내부 코드 : addFlags(FLAG_FULLSCREEN)


### Ch.window.fullOff()
```kt
Ch.window.fullOff(act:AppCompatActivity)
```
* 풀 스크린 사이즈로 보이게 한 것을 취소한다.
* 내부 코드 : clearFlags(FLAG_FULLSCREEN)

### Ch.window.screenOn()
```kt
Ch.window.screenOn(act:AppCompatActivity)
```
* 화면이 꺼지지 않게 한다.(잠금모드로 변경이 안 됨)
* 내부 코드 : addFlags(FLAG_KEEP_SCREEN_ON)

### Ch.window.screenOff()
```kt
Ch.window.screenOff(act:AppCompatActivity)
```
* 화면이 꺼지지 않게 한 것을 취소한다.
* 내부 코드 : clearFlags(FLAG_KEEP_SCREEN_ON)


### Ch.window.noTitleBar()
```kt
Ch.window.noTitleBar(act:AppCompatActivity)
```
* 타이틀 바가 없는 상태로 만듬

### Ch.window.landscape()
```kt
Ch.window.landscape(act:AppCompatActivity)
```
* 화면을 가로 모드로 고정되게 함

### Ch.window.landscapeSensor()
```kt
Ch.window.landscapeSensor(act:AppCompatActivity)
```
* 가로모드가 기본이지만 센서로 변경 가능하다.


### Ch.window.landscapeReverse()
```kt
Ch.window.landscapeSensor(act:AppCompatActivity)
```
* 가로모드를 180도 회전

### Ch.window.portrait()
```kt
Ch.window.portrait(act:AppCompatActivity)
```
* 화면을 세로 모드로 고정되게 함


### Ch.window.portraitSensor()
```kt
Ch.window.portraitSensor(act:AppCompatActivity)
```
* 세로모드가 기본이지만 센서로 변경 가능하다.


### Ch.window.portraitReverse()
```kt
Ch.window.portraitReverse(act:AppCompatActivity)
```
* 세로모드를 180도 회전


### Ch.window.toast()
```kt
Ch.window.toast(msg:String, isLong:Boolean = false)
```
* 토스트 메시지를 띄운다.