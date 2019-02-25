### App.looper[목차]
## ChLooper
* [App.looper()](https://github.com/ChelaFramework/kotlin/wiki/looper#applooper)

## ChLooper
### App.looper()
```kt
App.looper(block:ItemDSL.()->Unit):Sequence
```
* 메인 Thread에서 실행 처리
* time(Int) : 시간(초)
* delay(Int) : 딜레이(초)
* loop(Int) : 반복(개)
* block((ChItem)->Unit)) : 실행할 내용
* ended((ChItem)->Unit)) : 종료후 실행할 내용
* isInfinity(Boolean) : 계속 루프하는지 여부
* Return값 : Sequence(연산자 +나 next 메서드로 여러개의 looper를 이을 수 있음)
```kt
App.looper{
    time = vm.time
    block = {
        vm.resumeAnimation(it)
        renderSync()
    }
} + {
    time = vm.title.time0
    ended = {App.router.unlockPush()}
    block = {
        vm.title.resumeAnimation(it)
        renderSync()
    }
}
```