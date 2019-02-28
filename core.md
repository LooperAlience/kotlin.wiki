## ChDate[목차]
* [Ch.date.offset()](https://github.com/ChelaFramework/kotlin/wiki/core#chdateoffset)

## ChMath[목차]
* [Ch.math.rand()](https://github.com/ChelaFramework/kotlin/wiki/core#chmathrand)

## ChReflect[목차]
* [Ch.reflect.fields()](https://github.com/ChelaFramework/kotlin/wiki/core#chreflectfields)

## statement[목차]
* [_try()](https://github.com/ChelaFramework/kotlin/wiki/core#_try)
* [_requiredNotNull()](https://github.com/ChelaFramework/kotlin/wiki/core#_requirednotnull)

# Type 확장함수[목차]
## Boolean
* [Boolean._true()](https://github.com/ChelaFramework/kotlin/wiki/core#boolean_true)
* [Boolean._false()](https://github.com/ChelaFramework/kotlin/wiki/core#boolean_false)
## String
* [String._shift()](https://github.com/ChelaFramework/kotlin/wiki/core#string_shift)
* [String._pop()](https://github.com/ChelaFramework/kotlin/wiki/core#string_pop)
* [String._firstUpper()](https://github.com/ChelaFramework/kotlin/wiki/core#string_firstUpper)
* [String._firstLower()](https://github.com/ChelaFramework/kotlin/wiki/core#string_firstLower)
* [String._notBlank()](https://github.com/ChelaFramework/kotlin/wiki/core#string_notBlank)
* [String._split()](https://github.com/ChelaFramework/kotlin/wiki/core#string_split)
## List
* [List<Pair<String, Any>>?._toString()](https://github.com/ChelaFramework/kotlin/wiki/core#listpairstring-any_tostring)
* [List<Pair<String, Any>>._stringify()](https://github.com/ChelaFramework/kotlin/wiki/core#listpairstring-any_stringify)
## MutableList
* [MutableList<T>._shift()](https://github.com/ChelaFramework/kotlin/wiki/core#mutablelist_shift)
* [MutableList<T>._pop()](https://github.com/ChelaFramework/kotlin/wiki/core#mutablelist_pop)
* [MutableList<T>._notEmpty()](https://github.com/ChelaFramework/kotlin/wiki/core#mutablelist_notEmpty)
* [MutableList<T>._allStack()](https://github.com/ChelaFramework/kotlin/wiki/core#mutablelist_allStack)
* [MutableList<T>._cutStack()](https://github.com/ChelaFramework/kotlin/wiki/core#mutablelist_cutStack)
## MutableMap
* [Map<K, V>._toJSON()](https://github.com/ChelaFramework/kotlin/wiki/core#mapk-v_tojson)
## JSONArray
* [JSONArray._for()](https://github.com/ChelaFramework/kotlin/wiki/core#JSONArray_for)
* [JSONArray._toList()](https://github.com/ChelaFramework/kotlin/wiki/core#JSONArray_tolist)
* [JSONArray._get()](https://github.com/ChelaFramework/kotlin/wiki/core#JSONArray_get)
## JSONObject
* [JSONArray._for()](https://github.com/ChelaFramework/kotlin/wiki/core#jsonobject_for)
* [JSONArray._forObject()](https://github.com/ChelaFramework/kotlin/wiki/core#jsonobject_forobject)
* [JSONArray._forList()](https://github.com/ChelaFramework/kotlin/wiki/core#jsonobject_forList)
* [JSONArray._forString()](https://github.com/ChelaFramework/kotlin/wiki/core#jsonobject_forString)
* [JSONArray._forValue()](https://github.com/ChelaFramework/kotlin/wiki/core#jsonobject_forValue)
* [JSONArray._mapValue()](https://github.com/ChelaFramework/kotlin/wiki/core#jsonobject_mapValue)
* [JSONArray._map()](https://github.com/ChelaFramework/kotlin/wiki/core#jsonobject_map)
* [JSONArray._mapObject()](https://github.com/ChelaFramework/kotlin/wiki/core#jsonobject_mapObject)
* [JSONArray._mapString()](https://github.com/ChelaFramework/kotlin/wiki/core#jsonobject_mapString)
* [JSONArray._list()](https://github.com/ChelaFramework/kotlin/wiki/core#jsonobject_list)
* [JSONArray._object()](https://github.com/ChelaFramework/kotlin/wiki/core#jsonobject_object)
* [JSONArray._array()](https://github.com/ChelaFramework/kotlin/wiki/core#jsonobject_array)
* [JSONArray._string()](https://github.com/ChelaFramework/kotlin/wiki/core#jsonobject_string)
* [JSONArray._int()](https://github.com/ChelaFramework/kotlin/wiki/core#jsonobject_int)
* [JSONArray._long()](https://github.com/ChelaFramework/kotlin/wiki/core#jsonobject_long)
* [JSONArray._float()](https://github.com/ChelaFramework/kotlin/wiki/core#jsonobject_float)
* [JSONArray._double()](https://github.com/ChelaFramework/kotlin/wiki/core#jsonobject_boolean)


## ChDate
* Date 대한 함수들 모음

### Ch.date.offset()
```kt
Ch.date.offset():Int
```
* Date의 offset을 리턴함

## ChMath
* Math 대한 함수들 모음

### Ch.math.rand()
```kt
Ch.math.rand(start:Int, end:Int):Int
Ch.math.rand(start:Double, end:Double):Int
```
* start(포함)~end(포함)까지의 랜덤 수를 리턴함
```kt
val s = Ch.math.rand(1.5, 2.0)
val a = Ch.math.rand(0.2, 0.5)
val r = Ch.math.rand(-37.0, 37.0)
```

## ChReflect
### Ch.reflect.fields()
```kt
fields(cls: KClass<*>):Item
```

## statement
### _try()
```kt
_try(block:()->T)
```
* try catch 함수
* inline함수
```kt
_try{Ch.model.jsonToModel(json, arg[0])}?.let{
    res.result = it
    return@ch true
}
```
```kt
_try{JSONObject("$v")}?.let{
    res.extra[EXTRA_JSON] = it
    res.result = it
    true
}
```
```kt
_try{Ch.sql.db("seller")}?.let {
    val v = it.select("se_get") { User() }
    if (v.isNotEmpty()) {
        App.user = v[0]
        ...
    }
}
```

### _requiredNotNull()
```kt
_requiredNotNull(vararg v:Any?, block:()->Unit)
```

# Type 확장함수[목차]
## Boolean
### Boolean._true()
```kt
Boolean._true(block:()->Unit)
```
* inline함수

### Boolean._false()
```kt
Boolean._false(block:()->Unit)
```
* inline함수

## String
### String._shift()
```kt
String._shift():String
```
* 맨 앞에 한 글자를 없앤다.
```kt
"abc"._shift() //bc
```
```kt
var key = if(t == 'o') k else i.toString()
return key._shift()
```
```kt
if(updater == null) updater = mutableMapOf()
updater?.put(k._shift(), v)
```

### String._pop()
```kt
String._pop():String
```
* 맨 뒤에 한 글자를 없앤다.
```kt
"abc"._pop() //ab
```

### String._firstUpper()
```kt
String._firstUpper():String
```
* 맨 앞 글자를 대문자로 만든다.
```kt
"abc"._firstUpper() //Abc
```

### String._firstLower()
```kt
String._firstLower():String
```
* 맨 앞 글자를 소문자로 만든다.
```kt
"ABC"._firstLower() //aBC
```

### String._notBlank()
```kt
String._notBlank(block:(String)->Unit)
```
* 빈 문자열이 아니면 그 문자열을 가지고 block을 실행한다.
```kt
c.v._shift()._notBlank{if(c.p != null) st += c.p.clone(v=it)}
```


### String._split()
```kt
String._split(s:String):List<String>
```
* 받은 문자열로 split한 후 각각 trim해서 List<String>으로 만든다.
```kt
"a-b-c-d"._split("-")
```

## List
### List<Pair<String, Any>>?._toString()
```kt
List<Pair<String, Any>>?._toString():String
```
* List를 String으로 바꿈(k:v,k:v,k:v...)형태임
```kt
(it as JSONObject)._long(arg[0])?.let{v->
    val k = "${res.key}:${res.arg._toString()}"
    timestamp[k]?.let{t -> if(v > t) timestamp[k] = v else false} ?:
    run{timestamp[k] = v}
}
```

### List<Pair<String, Any>>?._stringify()
```kt
List<Pair<String, Any>>?._stringify():String
```
* List를 String으로 바꿈(json)형태임
```kt
http.extra[EXTRA_JSON] = arg._stringify()
```


## MutableList
### MutableList<T>._shift()
```kt
MutableList<T>._shift():T?
```
* 리스트의 첫 번째 아이템을 없앰
```kt
private val itemPool = mutableListOf<ChItem>()
itemPool._shift() ?: ChItem()
```

### MutableList<T>._pop()
```kt
MutableList<T>._pop():T?
```
* 리스트의 마지막 아이템을 없앰
```kt
ChThread.main(Runnable {
    base._pop(h, false)
    stack._pop()
    if (stack.isNotEmpty()) base._resume(stack.last(), true)
})
```

### MutableList<T>._notEmpty()
```kt
MutableList<T>._notEmpty(block:(MutableList<T>)->Unit)
```
* 리스트가 비어있지 않으면 그 리스트를 가지고 block을 실행한다.

### MutableList<T>._allStack()
```kt
MutableList<T>._allStack(block:(MutableList<T>)->Boolean)
```
* 리스트의 각각의 아이템을 돌면서 그 아이템으로 block를 실행하고 Boolean을 리턴한다.
```kt
stack._allStack{v, _->
    if (holder === v) {
        base._resume(holder, false)
        false
    } else {
        base._pop(holder, true)
        true
    }
}
```

### MutableList<T>._cutStack()
```kt
MutableList<T>._cutStack(block:(MutableList<T>)->Boolean)
```
* 리스트를 뒤에서부터 각각의 아이템을 돌면서 그 아이템으로 block를 실행하고 Boolean을 리턴한다.


## MutableMap
### Map<K, V>._toJSON()
```kt
Map<K, V>._toJSON():String
```
* Map을 json형식으로 바꿈
```kt
map?._toJSON()
```



## JSONArray
### JSONArray._for()
```kt
JSONArray._for(block:(i:Int, v:T)->Unit)
```
* JSONArray를 돌면서 인덱스와, 아이템(i:Int, v:T)으로 각각 block을 실행한다.
```kt
res._array("remove")?._for<String>{ _, v->
    _try{Res("", JSONObject(db.s("ch_getId", "id" to v))).remove()}
    db.exec("ch_remove", "id" to v)
}
```

### JSONArray._toList()
```kt
JSONArray._toList():List<T>?
```
* JSONArray를 List로 만든다.(Type으로)
```kt
when(it){
    is String->it
    is JSONArray -> it._toList<String>()?.joinToString(" ")
    else->null
}
```
```kt
json.getJSONArray("error")._toList<JSONObject>()?.forEach{
    when(it._string("method")){
        "alert"-> AppVM.alert(it._string("message") ?: Ch.i18n["alert.error"], AppVM.lastScanned)
    }
}
```


### JSONArray._get()
```kt
JSONArray._get(idx:Int)
```
* JSONArray의 index로 해당 아이템을 리턴한다.


## JSONObject

### JSONObject._for()
```kt
JSONObject._for(key:String? = null, block:(key:String, v:Any)->Unit)
```
* JSONObject를 돌면서 key와 아이템(v:Any)으로 각각 block을 실행한다.
```kt
o._for{k, v ->
    setter[k]?.let { s ->
        @Suppress("UNCHECKED_CAST")
        when (v) {
            is JSONObject -> obj(v, (getter[k]?.call(target) as? Model) ?: throw Exception("invalid key $k"))
            is JSONArray -> arr(v, (getter[k]?.call(target) as? MutableList<Any>) ?: throw Exception("invalid key $k"))
            else -> s.call(target, v)
        }
    }
}
```

### JSONObject._forObject()
```kt
JSONObject._forObject(key:String? = null, block:(key:String, v:JSONObject)->Unit)
```
* JSONObject를 돌면서 key와 아이템(obj:JSONObject)으로 각각 block을 실행한다.
```kt
res._forObject{k, obj->load(Res(k, obj))}
```
```kt
v._object("data")?._forObject{k, obj->
    val m = mutableMapOf<String, String>()
    obj._forString{k, v->m[k] = v}
    data[k] = m
}
```

### JSONObject._forList()
```kt
JSONObject._forList(key:String? = null, block:(key:String, list:List<T>)->Unit)
```
* JSONObject를 돌면서 key와 아이템(list:List<T>)으로 각각 block을 실행한다.


### JSONObject._forString()
```kt
JSONObject._forString(key:String? = null, block:(key:String, v:String)->Unit)
```
* JSONObject를 돌면서 key와 아이템(v:String)으로 각각 block을 실행한다.
```kt
obj._forString{k, v->m[k] = v}
```
```kt
this._forString{key, v->block(v)?.let{map[key] = it}}
```

### JSONObject._forString()
```kt
JSONObject._forString(key:String? = null, block:(key:String, v:Any)->Unit)
```
* JSONObject를 돌면서 key와 아이템(v:Any)으로 각각 block을 실행한다.
```kt
obj._forValue { key, v ->
    when(key.toLowerCase()) {
        "strokewidth" -> {
            if (v is Number) arg += Param.StrokeWidth(v.toInt())
            else if (v is String) reV.num(v)?.let {arg += Param.StrokeWidth(it.toInt())}
        }
        "corner" -> {
            if (v is Number) arg += Param.Corner(v.toFloat())
            else if (v is String) reV.num(v)?.let {arg += Param.Corner(it.toFloat())}
        }
        "strokecolor" -> arg += Param.StrokeColor("$v")
        "solid" -> arg += Param.Solid("$v")
        else -> Param::class.sealedSubclasses.
            find { it.simpleName?.toLowerCase() == key.toLowerCase() }?.
            let {it.objectInstance}?.let{arg += it}
    }
}
```

### JSONObject._mapValue()
```kt
JSONObject._mapValue():Map<String, T>?
```
* JSONObject를 Map<String, T>형으로 변환한다.
```kt
private var map:Map<String, Any>? = v._mapValue() //v는 JSONObject
```

### JSONObject._map()
```kt
JSONObject._map(block:(Any)->T?):Map<String, T>?
```
* JSONObject를 Map<String, T>형으로 변환되고 돌면서 아이템(v:Any)으로 각각 block을 실행한다.
```kt
it._map{
    when(it){ //it은 Any
        is String->it
        is JSONArray -> it._toList<String>()?.joinToString(" ")
        else->null
    }
}
```

### JSONObject._mapObject()
```kt
JSONObject._mapObject(block:(JSONObject)->T?):Map<String, T>?
```
* JSONObject를 Map<String, T>형으로 변환되고 돌면서 아이템(v:JSONObject)으로 각각 block을 실행한다.
```kt
v._object("request")?._mapObject{ //it은 JSONObject
    ApiRequest(
        it._string("name"),
        it._string("rules"),
        it._string("task")?.split("|")?.map{it.trim()}
    )
}
```



### JSONObject._mapString()
```kt
JSONObject._mapString(block:(String)->T?):Map<String, T>?
```
* JSONObject를 Map<String, T>형으로 변환되고 돌면서 아이템(v:String)으로 각각 block을 실행한다.
```kt
it._mapString{Font(it)} //it은 String
```


### JSONObject._list()
```kt
JSONObject._list(vararg key:String):List<T>?
```
* JSONObject에서 특정 key를 가진 아이템을 List<T>형태로 리턴함
```kt
obj._list<String>("gradient")?.map{Color.parseColor(it)}?.let {
    if(it.isNotEmpty()) arg += Param.Gradient(it.toIntArray())
}
```

### JSONObject._get()
```kt
JSONObject._get(vararg key:String):Any?
```
* JSONObject에서 특정 key를 가진 아이템을 Any형태로 리턴함



### JSONObject._object()
```kt
JSONObject._object(vararg key:String):JSONObject?
```
* JSONObject에서 특정 key를 가진 아이템을 JSONObject형태로 리턴함
```kt
v._object("data")?._forObject{k, obj->
    val m = mutableMapOf<String, String>()
    obj._forString{k, v->m[k] = v}
    data[k] = m
}
```
```kt
it._object("data")?.let{json->
    if(arg.size == 1){
        _try{Ch.model.jsonToModel(json, arg[0])}?.let{
            res.result = it
            return@ch true
        }
    }else{
        res.result = json
        return@ch true
    }
}
```

### JSONObject._array()
```kt
JSONObject._array(vararg key:String):JSONArray?
```
* JSONObject에서 특정 key를 가진 아이템을 JSONArray형태로 리턴함
```kt
res._array("remove")?._for<String>{ _, v->
    _try{Res("", JSONObject(db.s("ch_getId", "id" to v))).remove()}
    db.exec("ch_remove", "id" to v)
}
```


### JSONObject._string()
```kt
JSONObject._string(vararg key:String):String?
```
* JSONObject에서 특정 key를 가진 아이템을 String형태로 리턴함
```kt
v._string("id")?.let{id = it}
```
```kt
it._string("language")?.let{ChI18n(it)}
```
```kt
when(it._string("method")){
    "alert"-> AppVM.alert(it._string("message") ?: Ch.i18n["alert.error"], AppVM.lastScanned)
}
```

### JSONObject._int()
```kt
JSONObject._int(vararg key:String):Int?
```
* JSONObject에서 특정 key를 가진 아이템을 Int형태로 리턴함
```kt
if (json._int("islogin") == 1) App.router.push(Main, false)
```

### JSONObject._long()
```kt
JSONObject._long(vararg key:String):Long?
```
* JSONObject에서 특정 key를 가진 아이템을 Long형태로 리턴함
```kt
(it as JSONObject)._long(arg[0])?.let{v->
    val k = "${res.key}:${res.arg._toString()}"
    timestamp[k]?.let{t -> if(v > t) timestamp[k] = v else false} ?:
    run{timestamp[k] = v}
}
```


### JSONObject._float()
```kt
JSONObject._float(vararg key:String):Float?
```
* JSONObject에서 특정 key를 가진 아이템을 Float형태로 리턴함


### JSONObject._double()
```kt
JSONObject._double(vararg key:String):Double?
```
* JSONObject에서 특정 key를 가진 아이템을 Float형태로 리턴함


### JSONObject._boolean()
```kt
JSONObject._boolean(vararg key:String):Boolean?
```
* JSONObject에서 특정 key를 가진 아이템을 Float형태로 리턴함