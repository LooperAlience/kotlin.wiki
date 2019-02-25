### App.looper[목차]
* [App.looper()](https://github.com/ChelaFramework/kotlin/wiki/looper#applooper)

### App.looper()
```kt
App.looper(block:ItemDSL.()->Unit):Sequence
```
* 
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