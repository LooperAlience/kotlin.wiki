## Ch.app

### Ch.app.appVersion()
```kt
Ch.app.appVersion():String
```
애플리케이션의 버전을 가져옴
```kt
Log.i("ch", Ch.app.appVersion()) //1.0
```

### Ch.app.deviceId()
```kt
Ch.app.deviceId():String
```
단말기 고유 값(디바이스가 최초 Boot 될때 생성 되는 64-bit 값)을 가져옴
```kt
Log.i("ch", Ch.app.deviceId()) //9774d56d682e549c
```

### Ch.app.deviceModel()
```kt
Ch.app.deviceModel():String
```
단말기 모델(디바이스 기종)을 가져옴
```kt
Log.i("ch", Ch.app.deviceModel()) //SHW-M250S
```

### Ch.app.deviceVersion()
```kt
Ch.app.deviceVersion():String
```
단말기 OS 버전을 가져옴
```kt
Log.i("ch", Ch.app.deviceVersion()) //2.3.6
```

### Ch.app.resS2I()
```kt
Ch.app.resS2I(type:String, name:String):Int
* type의 종류 "drawable", "id", "layout", "font", "string" 
```
문자열로 Resource 가져오기
```kt
resS2I("drawable", "image")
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
