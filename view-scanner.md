### Ch.scanner[목차]
* [Ch.scanner.get()](https://github.com/ChelaFramework/kotlin/wiki/view-scanner#chscannerget)

##ChScanner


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
