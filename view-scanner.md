### Ch.scanner[목차]
* [Ch.scanner.get()](https://github.com/ChelaFramework/kotlin/wiki/view-scanner#chscannerget)
* [Ch.scanner.scan()](https://github.com/ChelaFramework/kotlin/wiki/view-scanner#chscannerscan)

### Ch.ChScanned[목차]
* [render()](https://github.com/ChelaFramework/kotlin/wiki/view-scanner#render)
* [renderSync()](https://github.com/ChelaFramework/kotlin/wiki/view-scanner#renderSync)
* [subView()](https://github.com/ChelaFramework/kotlin/wiki/view-scanner#subView)

## ChScanner
* 스캐너

### Ch.scanner.get()
```kt
get(k:Any): ChScanned?
```
* 스캔한 ChScanned를 얻음

### Ch.scanner.scan()
```kt
scan(id:Any, view:View): ChScanned
```
* View를 스캔함, 스캔한 ChScanned를 얻음
```kt
Ch.scanner.scan("hika", root).render()
```
```kt
private var scan:ChScanned? = null
scan = Ch.scanner.scan(this, view)
```
```kt
Ch.scanner.scan(this, base.inflate(R.layout.main)).render()
```

## ChScanned(class)
* 스캔된 결과물

### render()
```kt
render(v: View? = null): View
```
* 스캔된 결과물(ChScanItem)들에게 render를 호출함. ChScanItem이 각각 view를 갱신함
* 언제나 호출 가능(메인 쓰레드를 만들고 render가 됨)
```kt
Ch.scanner.scan("hika", root).render()
```

### renderSync()
```kt
renderSync()
```
* 스캔된 결과물(ChScanItem)들에게 render를 호출함. ChScanItem이 각각 view를 갱신함
* 메인 쓰레드임을 확신할 때 사용할 수 있다. (그 대신 render보다 가벼움)
```kt
App.looper{
    time = 1000
    block = {
        alertHeight = it.bounceOut(0.0, 30.0.DptoPx)
        scanned.renderSync()
    }
}
```

### subView()
```kt
subView(key:String):View?
```
* 특정키로 Scanned의 View를 얻고 싶을 때 사용
```kt
```


