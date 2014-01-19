
```
var num = 0;
var worker = undefined;
var console = function(){
   console.log(num+=2)
}
//定義定時工作者
worker = setInterval(console,1000);
//關掉定時工作者
clearInterval(worker);
//回傳值顯示為1，表示開啟過一次。
console.log(worker);

//定義定時工作者
worker = setInterval(console,1000);
//關掉定時工作者
clearInterval(worker);
//回傳值顯示為2，表示開啟過兩次。
console.log(worker);

```

Demo:http://jsbin.com/EsIZePe/2/edit