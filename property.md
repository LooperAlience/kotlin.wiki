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
## Image
* [Ch.prop.image()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropimage)
## Layout
* [Ch.prop.width()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropwidth)
* [Ch.prop.height()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropheight)
* [Ch.prop.margin()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropmargin)
* [Ch.prop.marginStart()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropmarginStart)
* [Ch.prop.marginEnd()](https://github.com/ChelaFramework/kotlin/wiki/property#marginEnd)
* [Ch.prop.marginTop()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropmarginTop)
* [Ch.prop.marginBottom()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropmarginBottom)
## Text
* [Ch.prop.text()](https://github.com/ChelaFramework/kotlin/wiki/property#chproptext)
* [Ch.prop.textSize()](https://github.com/ChelaFramework/kotlin/wiki/property#chproptextSize)
* [Ch.prop.textScaleX()](https://github.com/ChelaFramework/kotlin/wiki/property#chproptextScaleX)
* [Ch.prop.lineSpacing()](https://github.com/ChelaFramework/kotlin/wiki/property#chproplineSpacing)
* [Ch.prop.textColor()](https://github.com/ChelaFramework/kotlin/wiki/property#chproptextColor)
* [Ch.prop.textAlignment()](https://github.com/ChelaFramework/kotlin/wiki/property#chproptextAlignment)
* [Ch.prop.hint()](https://github.com/ChelaFramework/kotlin/wiki/property#chprophint)
* [Ch.prop.maxLines()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropmaxLines)
* [Ch.prop.maxLength()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropmaxLength)
* [Ch.prop.allCaps()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropallCaps)
* [Ch.prop.fontFamily()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropfontFamily)
* [Ch.prop.font()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropfont)
* [Ch.prop.inputType()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropinputType)
## View
* [Ch.prop.tag()](https://github.com/ChelaFramework/kotlin/wiki/property#chproptag)
* [Ch.prop.isEnabled()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropisEnabled)
* [Ch.prop.visibility()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropvisibility)
* [Ch.prop.background()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropbackground)
* [Ch.prop.shadow()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropshadow)
* [Ch.prop.x()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropx)
* [Ch.prop.y()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropy)
* [Ch.prop.z()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropz)
* [Ch.prop.scaleX()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropscaleX)
* [Ch.prop.scaleY()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropscaleY)
* [Ch.prop.rotation()](https://github.com/ChelaFramework/kotlin/wiki/property#chproprotation)
* [Ch.prop.alpha()](https://github.com/ChelaFramework/kotlin/wiki/property#chpropalpha)
* [Ch.prop.paddingStart()](https://github.com/ChelaFramework/kotlin/wiki/property#chproppaddingStart)
* [Ch.prop.paddingEnd()](https://github.com/ChelaFramework/kotlin/wiki/property#chproppaddingEnd)
* [Ch.prop.paddingTop()](https://github.com/ChelaFramework/kotlin/wiki/property#chproppaddingTop)
* [Ch.prop.paddingBottom()](https://github.com/ChelaFramework/kotlin/wiki/property#chproppaddingBottom)
* [Ch.prop.padding()](https://github.com/ChelaFramework/kotlin/wiki/property#chproppadding)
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


## Image

### Ch.prop.image()
```kt
Ch.prop.image(view: View, v:Int) // ResourceID
Ch.prop.image(view: View, v:String) // Drawable name
Ch.prop.image(view: View, v:Drawable) // Drawable
Ch.prop.image(view: View, v:Bitmap) // Bitmap
```
ImageView에 image 설정
```kt
Ch.prop.image(imageView, ResourceID)
```

## Layout

### Ch.prop.width()
```kt
Ch.prop.width(view: View, v:Number)
```
view에 width 설정
```kt
Ch.prop.layout.width(v, 14.0.DptoPx)
```

### Ch.prop.height()
```kt
Ch.prop.height(view: View, v:Number)
```
view에 height설정
```kt
Ch.prop.layout.height(v, 14.0.DptoPx)
```