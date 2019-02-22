### Ch.prop[목차]
## Event
* [Ch.prop.click()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropclick)
* [Ch.prop.longClick()](https://github.com/ChelaFramework/kotlin/wiki/property#chproplongclick)
* [Ch.prop.clickable()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropclickable)
* [Ch.prop.longClickable()](https://github.com/ChelaFramework/kotlin/wiki/property#chproplongclickable)
* [Ch.prop.focusChange()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropfocusChange)
* [Ch.prop.focusable()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropfocusable)
* [Ch.prop.focusableInTouchMode()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropfocusableInTouchMode)
* [Ch.prop.focus()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropfocus)
* [Ch.prop.textChanged()](https://github.com/ChelaFramework/kotlin/wiki/property#chproptextchanged)
* [Ch.prop.down()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropdown)
* [Ch.prop.up()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropup)
* [Ch.prop.move()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropmove)
***


## Event

### Ch.prop.click()
```kt
Ch.prop.click(view: View, v:OnClickListener)
```
View에 클릭 리스너 처리
```kt
Ch.prop.click(view, View.OnClickListener { ... })
```

### Ch.prop.longClick()
```kt
Ch.prop.longClick(view: View, v:OnLongClickListener)
```
View에 롱 클릭 리스너 처리
```kt
Ch.prop.longClick(view, View.OnLongClickListener{ ... })
```

### Ch.prop.clickable()
```kt
Ch.prop.clickable(view: View, v:Boolean)
```
View에 clickable 처리
```kt
Ch.prop.clickable(view, true)
```

### Ch.prop.longClickable()
```kt
Ch.prop.longClickable(view: View, v:Boolean)
```
View에 LongClickable 처리
```kt
Ch.prop.longClickable(view, true)
```

### Ch.prop.focusChange()
```kt
Ch.prop.focusChange(view: EditText, v:OnFocusChangeListener)
```
View에 OnFocusChangeListener 처리
```kt
Ch.prop.focusChange(view, View.OnFocusChangeListener{ ... })
```

### Ch.prop.focusable()
```kt
Ch.prop.focusable(view: View, v:Boolean)
Ch.prop.focusable(view: View, v:Number)
Ch.prop.focusable(view: View, v:Any)
```
View에 focusable 처리
```kt
Ch.prop.focusable(view, true)
```

### Ch.prop.focusableInTouchMode()
```kt
Ch.prop.focusableInTouchMode(view: View, v:Boolean)
```
View에 FocusableInTouchMode 처리
```kt
Ch.prop.focusableInTouchMode(view, true)
```

### Ch.prop.focus()
```kt
Ch.prop.focus(view: View, v:Boolean)
```
View에 focus 처리
```kt
Ch.prop.focus(view, true)
```

### Ch.prop.textChanged()
```kt
Ch.prop.textChanged(view: EditText, v:Ch.OnTextChanged)
```
View에 TextChangedListener 처리
```kt
val textChanged = object: Ch.OnTextChanged(){
    override fun onChanged(view: EditText, s:CharSequence, start:Int, before:Int, count:Int){
        val v = "$s"
        ...
    }
}
Ch.prop.textChanged(view, textChanged)
```

### Ch.prop.down()
```kt
Ch.prop.down(view: View, v:Ch.Touch)
```
View에 down 처리
```kt
val down = object:Ch.Touch{
    override fun onTouch(e:MotionEvent):Boolean{
        ... 
        return true
    }
}
Ch.prop.down(view, down)
```

### Ch.prop.up()
```kt
Ch.prop.up(view: View, v:Ch.Touch)
```
View에 up처리
```kt
val up = object:Ch.Touch{
    override fun onTouch(e:MotionEvent):Boolean{
        ... 
        return true
    }
}
Ch.prop.down(view, up)
```

### Ch.prop.move()
```kt
Ch.prop.move(view: View, v:Ch.Touch)
```
View에 move처리
```kt
val move = object:Ch.Touch{
    override fun onTouch(e:MotionEvent):Boolean{
        ... 
        return true
    }
}
Ch.prop.move(view, move)
```