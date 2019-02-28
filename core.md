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
* [Map<K, V>._toJSON()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
## JSONArray
* [JSONArray._for()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
* [JSONArray._toList()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
* [JSONArray._get()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
* [JSONArray._forObject()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
* [JSONArray._forList()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
* [JSONArray._forString()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
* [JSONArray._forValue()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
* [JSONArray._mapValue()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
* [JSONArray._map()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
* [JSONArray._mapObject()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
* [JSONArray._mapString()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
* [JSONArray._list()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
* [JSONArray._object()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
* [JSONArray._array()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
* [JSONArray._string()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
* [JSONArray._int()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
* [JSONArray._long()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
* [JSONArray._float()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)
* [JSONArray._double()](https://github.com/ChelaFramework/kotlin/wiki/core#chstring_shift)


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