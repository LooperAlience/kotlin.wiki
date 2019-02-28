### resource[목차]
## Ch.res
* [Ch.res.load()](https://github.com/ChelaFramework/kotlin/wiki/resource#chresload)



## Ch.res
* Ch 생성자에서 두번째 인자로 받은 path에서 각각 res처리(i18n, font, style, shape, api, ruleset, query, db)를 자동으로 한다.

```kt
//App.kt
Ch(this, "setting.json")
```
```kt
// setting.json
{
  "inited": {
    "api": {
      "gateway": {
        "url": "http://www.bsidesoft.com:9980/seller2/api/gateway",
        "method": "POST",
        "requestTask":"akey|sheader|gateway|aes",
        "responseTask":"pkey|aes|json|error|data",
        "request":{
          "id":{}
        }
      }
    },
    "i18n": {
      "language":"en",
      "footer": {
        "ver": 1,
        "isOne": "en",
        "data": {
          "en": {
            "footer": "2019 ©Zalagar Seoul All Rights Reserved."
          }
        }
      }
    },
    "shape": {
      "inputFocus": {
        "corner": "5dp",
        "strokeWidth": "1.5dp",
        "strokeColor": "#18ba9b",
        "solid": "#ffffff"
      }
    },
    "font":{
      "nn":"https://www.bsidesoft.com/hika/nanum.png"
    },
    "style": {
      "actionbar": {
        "background": "#18ba9b"
      },
      "alert": {
        "background": "#fa635c",
        "textColor": "#ffffff",
        "textSize": "12dp"
      }
    },
    "ruleset":{
	"se":{
		"userid":"string|firstlower|lowernum|minLength[4]|maxLength[30]",
		"useridInput":"string|firstlower|lowernum|maxLength[30]",
		"pass":"string|noblank|minLength[4]|maxLength[30]",
		"passInput":"string|noblank|maxLength[30]",
		"name":"string|minLength[1]|maxLength[255]",
		"email":"string|email|minLength[4]|maxLength[255]",
		"phone":"string|maxLength[255]",
		"authtoken":"string|maxLength[255]"
	}
    },
    "query":{
	"se_add":[
	  "REPLACE into seller(userid,name,email,phone,authtoken)values(",
	  "@userid:se.userid@, @name:se.name@, @email:se.email@, @phone:se.phone@, @authtoken:se.authtoken@)"
	],
	"se_get":"select userid,name,email,phone,authtoken,regdate from seller limit 1"
    },
    "db": {
      "seller": {
        "isDefault": true,
        "asset":"seller.mp4",
        "keyProvider":"base"
      }
    }
  }
}
```

### Ch.res.load()
```kt
Ch.res.load(res:JSONObject)
```
* 
```kt
if(Ch.net.isOn()){
    App.isLoading(true)
    Log.i("ch", "Ch.res.ids - ${Ch.res.ids}")
    val result = Ch.net.api("gateway", "id" to Ch.res.ids){
        Ch.res.load(it.result as JSONObject)
        go()
    }
    if(result.isFail()){
        Log.i("ch", result.msg )
        go()
    }
}
```
