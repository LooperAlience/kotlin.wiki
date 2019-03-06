## resource 초기 셋팅
* [resource 초기 셋팅](https://github.com/ChelaFramework/kotlin/wiki/resource#resource-초기-셋팅)
## Ch.res
* [Ch.res.load()](https://github.com/ChelaFramework/kotlin/wiki/resource#chresload)
## resource 수동으로 만들기
* i18n : [Ch.i18n.add()]()
* font : [Ch.style.addFont()]()
* style : [Ch.style.add()]()
* shape : [Ch.drawable.shape()]()
* api : [Ch.net.add()](https://github.com/ChelaFramework/kotlin/wiki/net#chnetadd)
* ruleset : [Ch.ruleset.add()]()
* query : [Ch.sql.addDb()](https://github.com/ChelaFramework/kotlin/wiki/db-%26-sql#chsqladdDb)
* db : [Ch.sql.addQuery()](https://github.com/ChelaFramework/kotlin/wiki/db-%26-sql#chsqladdquery)

## resource 초기 셋팅
* Ch 생성자에서 두번째 인자로 받은 path에서 각각의 resource(i18n, font, style, shape, api, ruleset, query, db)가 처리된다.
* 처음에 로컬파일에 있는 json을 읽어오고, 각각의 resource에 따라 리소스가 Res형태로 생성되서 DB에 id와 내용이 들어간다.
* 인터넷이 사용이 안 되는 환경이면 이 로컬파일의 내용들로만 실행이 된다.
* 호스트 코드에서 gateway로 선언한 api로 통신해서 json을 불러오고 이 내용으로 리소스가 Res형태로 DB에 삭제, 변경, 추가된다. * [아래 Ch.res.load() 참고](https://github.com/ChelaFramework/kotlin/wiki/resource#chresload)
* [참고 Ch init함수](https://github.com/ChelaFramework/kotlin/wiki/Chela-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC#ch)
```kt
//App.kt
//Ch(application:Application, path:String = "")
Ch(this, "setting.json")
```
```kt
// setting.json
// "inited"가 db에 저장될 때의 key
{
  "inited": {
    "api": {
      "gateway": {
        "url": "http://www.bsidesoft.com:9980/seller2/api/gateway",
        "method": "POST",
        "requestTask": "akey|sheader|gateway|aes",
        "responseTask": "pkey|aes|json|error|data",
        "request": {
          "id": {}
        }
      }
    },
    "i18n": {
      "language": "en",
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
    "font": {
      "nn": "https://www.bsidesoft.com/hika/nanum.png"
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
    "db": {
      "seller": {
        "isDefault": true,
        "asset": "seller.mp4",
        "keyProvider": "base"
      }
    }
  }
}
```


## Ch.res
### Ch.res.load()
```kt
Ch.res.load(res:JSONObject)
```
* Resource json을 불러온다.
* 각각의 Resource(i18n, font, style, shape, api, ruleset, query, db)에 따라 리소스가 Res형태로 생성되서 DB에 내용이 들어가게 된다. 
* "remove"에 삭제할 key를 적어주면 해당하는 데이터는 다 지워준다.

```kt
//http://www.bsidesoft.com:9980/seller2/api/gateway의 내용
// "gateway#1"가 db에 저장될 때의 key
{
  "data": {
    "remove": [
      "old1",
      "old2"
    ],
    "gateway#1": {
      "api": {
        "base": "https://seller2.bsidesoft.com/",
        "islogin": {
          "url": "/api/?member/islogin",
          "method": "POST",
          "requestTask": "sheader",
          "responseTask": "json|data",
          "request": {
            "authtoken": {}
          }
        },
        "login": {
          "url": "/api/?member/signin",
          "method": "POST",
          "requestTask": "sheader|jsonBody",
          "responseTask": "json|authtoken|error|data[us.slab.seller.vo.User]",
          "request": {
            "userid": {
              "name": "userid",
              "rules": "se.userid"
            },
            "pass": {
              "name": "userpw",
              "rules": "se.pass"
            }
          }
        }
      },
      "ruleset": {
        "se": {
          "userid": "string|firstlower|lowernum|minLength[4]|maxLength[30]",
          "useridInput": "string|firstlower|lowernum|maxLength[30]",
          "pass": "string|noblank|minLength[4]|maxLength[30]",
          "passInput": "string|noblank|maxLength[30]",
          "name": "string|minLength[1]|maxLength[255]",
          "email": "string|email|minLength[4]|maxLength[255]",
          "phone": "string|maxLength[255]",
          "authtoken": "string|maxLength[255]"
        }
      },
      "query": {
        "se_add": [
          "REPLACE into seller(userid,name,email,phone,authtoken)values(",
          "@userid:se.userid@, @name:se.name@, @email:se.email@, @phone:se.phone@, @authtoken:se.authtoken@)"
        ],
        "se_get": "select userid,name,email,phone,authtoken,regdate from seller limit 1"
      }
    }
  }
}
```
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
