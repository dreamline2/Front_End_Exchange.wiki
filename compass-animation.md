**因為COMPASS 他沒有所謂的自己的ANIMATION COMPASS 所以自己做了一個 MIXIN 可以做參考。**

```
@mixin keyframes($animation-name) {
  @-webkit-keyframes $animation-name {
    @content;
  }
  @-moz-keyframes $animation-name {
    @content;
  }
  @keyframes $animation-name {
    @content;
  }
}

@mixin animation($animation){
-webkit-animation: #{$animation};;
-moz-animation: #{$animation};;
-o-animation: #{$animation};;
animation:#{$animation};;}
```
# 使用方法

```
.class{
@include animation('cssAnimation 20s infinite linear');
}

@include keyframes(cssAnimation){
	0%{
	   @include transform(rotate(360deg));}

	100%{
		@include transform(rotate(0deg));} 
	}


```