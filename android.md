## Ch.app
### Ch.app.appVersion()
```kt
Ch.app.appVersion():String
```
애플리케이션의 버전을 가져옴
```kt
Log.i("ch", Ch.app.appVersion()) //1.0
```

## Ch.clipBoard
### Ch.clipBoard.copy()
```kt
Ch.clipBoard.copy(v:String):Unit
```
임의의 데이터를 시스템 클립보드에 저장
```kt
Ch.clipBoard.copy("str")
```
