**scss**
```
/*使用前先import這個檔案*/
@import "compass";

/*全部圓角*/
#border-radius {
  @include border-radius(25px); 
}

/*左上圓角*/
#border-radius-top-left { 
  @include border-corner-radius(top,left,25px); 
}

/*右上圓角*/
#border-radius-top-right {
  @include border-corner-radius(top,right,25px); 
}

/*左下圓角*/
#border-radius-bottom-left {
  @include border-corner-radius(bottom,left,25px); 
}

/*右下圓角*/
#border-radius-bottom-right {
  @include border-corner-radius(bottom,right,25px); 
} 

/*上圓角*/
#border-radius-top {
  @include border-top-radius(25px); 
}

/*下圓角*/
#border-radius-bottom {
  @include border-bottom-radius(25px);
}

/*左圓角*/
#border-radius-left {
  @include border-left-radius(25px); 
}

/*右圓角*/
#border-radius-right {
  @include border-right-radius(25px); 
}

/*四邊控制*/
#border-radius-combo {
  @include border-corner-radius(top, left, 40px);
  @include border-corner-radius(top, right, 5px);
  @include border-corner-radius(bottom, left, 15px);
  @include border-corner-radius(bottom, right, 30px); 
}

/*clearfix可以直接寫*/
.title{
  @include pie-clearfix;
}
```
/*-------------------------------------------------------------------------------------*/

阿秉2013-11-25
compass 現在比較方便了一點

直接@import "compass";
同時會時會有RESET 跟 CSS3的套件可以使用

所以在border-radius 部用這麼麻煩 mixin一個給他。 太囉嗦

##參考資料
- http://compass-style.org/reference/compass/css3/border_radius/
- http://www.ruanyifeng.com/blog/2012/11/compass.html
- http://codepen.io/brain00021/pen/AgnqI
