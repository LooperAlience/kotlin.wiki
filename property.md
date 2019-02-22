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

### Ch.app.click()
```kt
Ch.app.click(view: View, v:OnClickListener)
```
View에 클릭 리스너 처리
```kt
Ch.prop.click(view, View.OnClickListener { ... })
```

### Ch.app.longClick()
```kt
Ch.app.longClick(view: View, v:OnLongClickListener)
```
View에 롱 클릭 리스너 처리
```kt
Ch.prop.longClick(view, View.OnLongClickListener{ ... })
```

### Ch.app.clickable()
```kt
Ch.app.clickable(view: View, v:Boolean)
```
View에 clickable 처리
```kt
Ch.prop.clickable(view, true)
```

### Ch.app.longClickable()
```kt
Ch.app.longClickable(view: View, v:Boolean)
```
View에 LongClickable 처리
```kt
Ch.prop.longClickable(view, true)
```

### Ch.app.focusChange()
```kt
Ch.app.focusChange(view: EditText, v:OnFocusChangeListener)
```
View에 OnFocusChangeListener 처리
```kt
Ch.prop.focusChange(view, View.OnFocusChangeListener{ ... })
```