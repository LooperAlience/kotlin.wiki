### Ch.app[목차]
* [Ch.app.appVersion()](https://github.com/ChelaFramework/kotlin/wiki/android#chappappversion)
* [Ch.app.deviceId()](https://github.com/ChelaFramework/kotlin/wiki/android#chappdeviceId)
* [Ch.app.deviceModel()](https://github.com/ChelaFramework/kotlin/wiki/android#chappdeviceModel)
* [Ch.app.deviceVersion()](https://github.com/ChelaFramework/kotlin/wiki/android#chappdeviceVersion)
* [Ch.app.resS2I()](https://github.com/ChelaFramework/kotlin/wiki/android#chappresS2I)
* [Ch.app.resDrawable()](https://github.com/ChelaFramework/kotlin/wiki/android#chappresDrawable)
* [Ch.app.resId()](https://github.com/ChelaFramework/kotlin/wiki/android#chappresId)
* [Ch.app.resLayout()](https://github.com/ChelaFramework/kotlin/wiki/android#chappresLayout)
* [Ch.app.resFont()](https://github.com/ChelaFramework/kotlin/wiki/android#chappresFont)
* [Ch.app.resName()](https://github.com/ChelaFramework/kotlin/wiki/android#chappresName)
* [Ch.app.drawable()](https://github.com/ChelaFramework/kotlin/wiki/android#chappdrawable)
* [Ch.app.bitmap2Drawable()](https://github.com/ChelaFramework/kotlin/wiki/android#chappbitmap2Drawable)
* [Ch.app.string()](https://github.com/ChelaFramework/kotlin/wiki/android#chappstring)
### Ch.clipBoard[목차]
* [Ch.clipBoard.copy()](https://github.com/ChelaFramework/kotlin/wiki/android#chclipBoardcopy)
### Ch.asset[목차]
* [Ch.asset.bytes()](https://github.com/ChelaFramework/kotlin/wiki/android#chassetbytes)
* [Ch.asset.string()](https://github.com/ChelaFramework/kotlin/wiki/android#chassetstring)
### Ch.keyboard[목차]
* [Ch.keyboard.hide()](https://github.com/ChelaFramework/kotlin/wiki/android#chkeyboardhide)
* [Ch.keyboard.show()](https://github.com/ChelaFramework/kotlin/wiki/android#chkeyboardshow)
### Ch.permission[목차]
* [Ch.permission()](https://github.com/ChelaFramework/kotlin/wiki/android#chpermission)
### Ch.shared[목차]
* [Ch.shared.name()](https://github.com/ChelaFramework/kotlin/wiki/android#chsharedname)
***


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

* type의 종류 "drawable", "id", "layout", "font", "string" ...
```
리소스 타입과 리소스 이름(문자열)으로 Resource ID 가져오기
```kt
resS2I("drawable", "image")
```

### Ch.app.resDrawable()
```kt
Ch.app.resDrawable(v: String):Int
```
리소스 이름(문자열)으로 Drawable Resource ID 가져오기
```kt
Ch.app.resDrawable("image")
```

### Ch.app.resId()
```kt
Ch.app.resId(v: String):Int
```
리소스 이름(문자열)으로 Id Resource ID 가져오기
```kt
Ch.app.resId("text0")
```

### Ch.app.resLayout()
```kt
Ch.app.resLayout(v: String):Int
```
리소스 이름(문자열)으로 Layout Resource ID 가져오기
```kt
Ch.app.resLayout("layout0")
```

### Ch.app.resFont()
```kt
Ch.app.resFont(v: String):Int
```
문자열로 Font Resource ID 가져오기
```kt
Ch.app.resFont("font0")
```

### Ch.app.resName()
```kt
Ch.app.resName(id: Int):String
```
Resource ID로 리소스의 EntryName 가져오기
```kt
Ch.app.resName(resID)
```

### Ch.app.drawable()
```kt
Ch.app.drawable(v:String):Drawable?
```
리소스 이름(문자열)으로 리소스의 Drawable 가져오기

```kt
Ch.app.drawable(Int):Drawable?
```
리소스 ID로 리소스의 Drawable 가져오기

```kt
Ch.app.drawable("image")
Ch.app.drawable(resID)
```

### Ch.app.bitmap2Drawable()
```kt
Ch.app.bitmap2Drawable(v:Bitmap): BitmapDrawable
```
Bitmap 타입을 BitmapDrawable로 변경
```kt
Ch.app.bitmap2Drawable(bitmap)
```

### Ch.app.string()
```kt
Ch.app.string(v:String):String
```
리소스 이름(문자열)으로 리소스의 String value 가져오기

```kt
Ch.app.string(v:Int):String
```
리소스 ID로 리소스의 String value 가져오기

```kt
Ch.app.string("str0")
Ch.app.string(resID)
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

## Ch.asset

### Ch.asset.bytes()
```kt
Ch.asset.bytes(path:String):ByteArray
```
안드로이드 Asset 파일 읽어서 ByteArray로 가져오기
```kt
Ch.asset.bytes(path: String, block:(ByteArray)->Unit)
```

```kt
FileOutputStream(db).use {
    it.write(Ch.asset.bytes(assetPath))
    it.close()
}
```

### Ch.asset.string()
```kt
Ch.asset.string(path:String):String
```
안드로이드 Asset 파일 읽어서 String으로 가져오기
```kt
Ch.asset.string(path: String, block:(String)->Unit)
```

```kt
JSONObject(Ch.asset.string(assetPath))
```

## Ch.keyboard

### Ch.keyboard.hide()
```kt
Ch.keyboard.hide(act:AppCompatActivity):Unit
```
안드로이드 키보드를 사라지게 함
```kt
Ch.keyboard.hide(activity)
```

### Ch.asset.show()
```kt
Ch.asset.show():Unit
Ch.asset.show(et:EditText)
```
안드로이드 키보드를 보이게 함

## Ch.permission
```kt
Ch.permission(act:AppCompatActivity, code:Int):Permission
```
안드로이드 퍼미션 처리기
* [[예제] 퍼미션 처리](https://github.com/ChelaFramework/kotlin/blob/master/app/src/main/java/chela/androidTest/MainActivity.kt)
```kt
with(Ch.permission(this, 15)){
    permissions(
        Manifest.permission.READ_CONTACTS,
        Manifest.permission.WRITE_CONTACTS,
        Manifest.permission.CALL_PHONE,
        Manifest.permission.READ_CALENDAR
    )
    ok{Log.i("ch", "all permitted")}
    neverAsk{Log.i("ch", "_never ask:$it")}
    denied{ p, res->
        Log.i("ch", "_denied:$p")
        res.request()
    }
    request()
}
override fun onRequestPermissionsResult(requestCode: Int, permissions: Array<String>, grantResults: IntArray){
    Ch.permission.result(this, requestCode, permissions, grantResults)
}
```

## Ch.shared

### Ch.shared.name()
```kt
Ch.shared.name(k:String):Item
```
SharedPreferences에 저장하고 값 가져오기
```kt
Ch.shared.name("ch").s("dp", rsaEncrypt(pw))
var pw = ChShared.name("ch").s("dp")
```