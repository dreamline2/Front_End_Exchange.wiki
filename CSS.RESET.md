# 自己需要的RESET 可以參考我會多放哪些東西
@import "compass";
@import "compass/reset";

@include box-sizing(border-box);

```
a,img{outline: none; /* for Firefox */

hlbr:expression(this.onFocus=this.blur()); /* for IE */}
```
```
a,img{
    outline: none; /* for Firefox */
    hlbr:expression(this.onFocus=this.blur()); /* for IE */}
```

```
input,textarea{outline:none} /*消除chrome黃色框*/
textarea{resize:none} /*不要縮放*/

```