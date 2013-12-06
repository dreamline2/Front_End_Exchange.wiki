#前言
>

函式分宣告式和執行式

宣告式：
```
//ex1:將匿名函式丟入變數中
var someFun = function() {}
//ex2:匿名函式
function(){}
//ex3:宣告函式
function someFun(){}
```
執行式：
```
//ex1:將匿名函式丟入變數中
someFun()
//ex2:匿名函式
(function(){})()
//ex3:宣告函式
someFun()
```

Setinterval(函式宣告式，時間_單位是毫秒)

```
var myVar = setInterval(myTimer,1000);

function myTimer(){
    console.log('something')
}
```
Setinterval(function(){somefun(argument)}，時間_單位是毫秒)

若宣告式要帶參數進去
```
var myVar = setInterval(function(){myTimer(data)},1000);

function myTimer(data){
    console.log(data)
}
```