**scss**
```
/*全部圓角*/
@mixin borderRound($radius: 5px){
          border-radius: $radius;
     -moz-border-radius: $radius;
  -webkit-border-radius: $radius;
}

/*上左右圓角*/
@mixin borderTopRound($radius: 5px){
            border-top-left-radius:$radius;
       -moz-border-top-left-radius:$radius;
    -webkit-border-top-left-radius:$radius;
            border-top-right-radius:$radius;
       -moz-border-top-right-radius:$radius;
    -webkit-border-top-right-radius:$radius;
}

/*下左右圓角*/
@mixin borderBottomRound($radius: 5px){
            border-bottom-left-radius:$radius;
       -moz-border-bottom-left-radius:$radius;
    -webkit-border-bottom-left-radius:$radius;
            border-bottom-right-radius:$radius;
       -moz-border-bottom-right-radius:$radius;
    -webkit-border-bottom-right-radius:$radius;
}

/*rgba背景色*/
@mixin rgba-bg-color($color, $opacity) {
    background: rgba($color, $opacity);
}

/*clearfix*/
@mixin clearfix{
  &:before, &:after{
    content:"";
    display:block;
  }
  &:after{
    clear:both;  /* For IE 6/7 */
  }
}

/* ------------------------ 我是分隔線 ------------------------ */

/*調用*/
.button{
  @include borderRound(10px);
  @include rgba-bg-color(black, 0.5);
}
.title{
  @include clearfix;
}
```
**css**
```
.button{
  border-radius: 10px;
  -moz-border-radius: 10px;
  -webkit-border-radius: 10px;
  background: rgba(0, 0, 0, 0.5);
}
.title:before, .title:after {
  content: "";
  display: block;
}
.title:after {
  clear: both;
}
```

/*-------------------------------------------------------------------------------------*/

阿秉2013-11-25
compass 現在比較方便了一點

直接@import "compass";
同時會時會有RESET 跟 CSS3的套件可以使用

所以在BORDER-radius 部用這麼麻煩 MIXIN一個給他。 太囉嗦

參考資料
http://compass-style.org/reference/compass/css3/border_radius/

http://www.ruanyifeng.com/blog/2012/11/compass.html

可以直接 

#border-radius {
  @include border-radius(25px); }//全部圓角
 
#border-radius-top-left {
  @include border-corner-radius(top,left,25px); }//左上圓角
 
#border-radius-top-right {
  @include border-corner-radius(top,right,25px); }//右上圓角
 
#border-radius-bottom-left {
  @include border-corner-radius(bottom,left,25px); }//左下圓角
 
#border-radius-bottom-right {
  @include border-corner-radius(bottom,right,25px); }//右下圓角
 
#border-radius-top {
  @include border-top-radius(25px); }//上圓角
 
#border-radius-bottom {
  @include border-bottom-radius(25px); }//下圓角
 
#border-radius-left {
  @include border-left-radius(25px); }//左圓角
 
#border-radius-right {
  @include border-right-radius(25px); }//右圓角
 
#border-radius-combo {
  @include border-corner-radius(top, left, 40px);
  @include border-corner-radius(top, right, 5px);
  @include border-corner-radius(bottom, left, 15px);
  @include border-corner-radius(bottom, right, 30px); }//四邊控制

or

http://codepen.io/brain00021/pen/AgnqI


<h1>clearfix可以直接寫</h1>

@include pie-clearfix;