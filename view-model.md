### ChViewModel[목차]
* [ChViewModel(abstract class)](https://github.com/ChelaFramework/kotlin/wiki/view-model#ChViewModelabstract-class)
* [start()](https://github.com/ChelaFramework/kotlin/wiki/view-model#start)


## ChViewModel(abstract class)
* ChViewModel를 상속해서 VM클래스를 만든다.
* style이 아닌 데이터를 바꾸는 것이 기본
* style인 속성의 경우 @PROP var alpha = 1.0 이렇게 앞에 @PROP를 붙인다.
```kt
//SigninVM
object SigninVM:ChViewModel(){
    override fun start(){
        holder.start()
        mx.forEachIndexed { i, _ -> mx[i] = 100.0 }
        ma.forEachIndexed { i, _ -> mx[i] = 0.0 }
    }
    override fun end(){
        holder.end()
        mx.forEachIndexed { i, _ -> mx[i] = 0.0 }
        ma.forEachIndexed { i, _ -> mx[i] = 0.0 }
    }
    override fun paused(){
        holder.paused()
    }
    val mx = mutableListOf(0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0)
}
```