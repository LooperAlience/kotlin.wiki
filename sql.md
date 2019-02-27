### sql[목차]
## Ch.sql
* [Ch.sql.addProvider()](https://github.com/ChelaFramework/kotlin/wiki/sql#chsqladdProvider)
* [Ch.sql.db()](https://github.com/ChelaFramework/kotlin/wiki/sql#chsqldb)
* [Ch.sql.addDb()](https://github.com/ChelaFramework/kotlin/wiki/sql#chsqladdDb)
* [Ch.sql.removeDb()](https://github.com/ChelaFramework/kotlin/wiki/sql#chsqlremoveDb)
* [Ch.sql.getQuery()](https://github.com/ChelaFramework/kotlin/wiki/sql#chsqlgetQuery)
* [Ch.sql.addQuery()](https://github.com/ChelaFramework/kotlin/wiki/sql#chsqladdQuery)
* [Ch.sql.removeQuery()](https://github.com/ChelaFramework/kotlin/wiki/sql#chsqlremoveQuery)

## DataBase
* [remove()](https://github.com/ChelaFramework/kotlin/wiki/sql#remove)
* [exec()](https://github.com/ChelaFramework/kotlin/wiki/sql#exec)
* [select()](https://github.com/ChelaFramework/kotlin/wiki/sql#select)
* [lastId()](https://github.com/ChelaFramework/kotlin/wiki/sql#lastId)
* [i()](https://github.com/ChelaFramework/kotlin/wiki/sql#i)
* [l()](https://github.com/ChelaFramework/kotlin/wiki/sql#l)
* [d()](https://github.com/ChelaFramework/kotlin/wiki/sql#d)
* [f()](https://github.com/ChelaFramework/kotlin/wiki/sql#f)
* [s()](https://github.com/ChelaFramework/kotlin/wiki/sql#s)


## Ch.sql
* DB에 대한 처리

### Ch.sql.addProvider()
```kt
Ch.sql.addProvider(k:String, provider:prov)
```
* provider를 추가


### Ch.sql.db()
```kt
Ch.sql.db(key:String)
```
* key로 db(DataBase 객체)를 가져옴

```kt
@JvmStatic lateinit var db:DataBase
db = ChSql.db("ch")
db.select("ch_get")?.forEach { _, arr ->
    val v = arr.map { "$it" }
    _try { JSONObject(v[1]) }?.let { Res(v[0], it).set() }
}
```
```kt
_try{Ch.sql.db("seller")}?.let {
    val v = it.select("se_get") { User() }
    if (v.isNotEmpty()) {
        App.user = v[0]
        Ch.net.api("islogin") {
            val json = it.result as JSONObject
            App.isLoading(false)
            if (json._int("islogin") == 1) App.router.push(Main, false)
            else {
                Signin.ok = {
                    App.router.push(Main, false)
                }
                App.modalRouter.push(Signin, false)
            }
        }
    }
}
```


### Ch.sql.addDb()
```kt
Ch.sql.addDb(k:String, create:String, assetPath:String?, pass:String?)
```
* db(DataBase 객체)를 추가함
* create에 들어간 key는 addQuery로 넣은 쿼리의 해당 DB의 생성자 key(내용은 'CREATE TABLE IF NOT EXISTS ch_res...')

```kt
Ch.sql.addDb("ch", "ch_create", null, null)
```


### Ch.sql.removeDb()
```kt
Ch.sql.removeDb(k:String)
```
* db(DataBase 객체)를 삭제함

```kt
Ch.sql.removeDb("ch")
```

### Ch.sql.getQuery()
```kt
Ch.sql.getQuery(key:String):ChQuery
```
* 해당 key로 된 query가 있으면 query(ChQuery 객체)를 리턴

```kt
val it = Ch.sql.getQuery(key) ?: run {
    msg = "invalid query:$key"
    return null
}
```

### Ch.sql.addQuery()
```kt
Ch.sql.addQuery(k:String, body:String)
```
* 쿼리 key와 내용을 add함

```kt
"""
ch_create--CREATE TABLE IF NOT EXISTS ch_res(
    res_rowid INTEGER PRIMARY KEY AUTOINCREMENT,
    id VARCHAR(255) NOT null,
    contents TEXT NOT null,
    UNIQUE(id)
);
ch_add--insert into ch_res(id,contents)values(@id:string@,@contents:string@);
ch_id--select count(*)from ch_res where id=@id:string@;
ch_remove--delete from ch_res where id=@id:string@;
ch_getId--select contents from ch_res where id=@id:string@;
ch_get--select id,contents from ch_res;
ch_list--select id from ch_res
""".split(";").forEach {
    val a = it.split("--")
    ChSql.addQuery(a[0].trim(), a[1].trim())
}
```

### Ch.sql.removeQuery()
```kt
Ch.sql.removeQuery(k:String)
```
* 해당 key를 가진 쿼리를 삭제함
