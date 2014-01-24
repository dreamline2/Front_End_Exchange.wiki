當建立建構式時，所有區域變數都會成為隱藏變數（也就是有var過的變數），從此只有內部可以取用此變數。 
假設建立全域變數就可以被外部所存取。 
若使用此種方式連屬性都得被放在return中

```
//建構式
function OperationInit(){
var number = 0;

return {
    plus:function(a){
        a = a || 1;
        number += a;
        return number
    },
    minus:function(a){
        a = a || 1;
        number -= a;
        return number
    }
    
}
}
//產生實體物件
var a = new OperationInit();
//a本身會被回傳一個自定義的API_list
a

```
所以為了安全儘量已API的形式去存取某些不想讓別人更改的變數
也就是利用return方式去建立可存取用API，此種方式無法用prototype新增API
因為prototype是需要實體對象才能新增方法
```
//constructor
function NewPeople(){ this.name="customer" }
//建立新的人物實體，this會指到這個人身上，並將name賦予給他
var a = new NewPeople()
//所以在建立原型新的屬性或方法時也會有同樣的方式賦予
//function NewPeople(){ this.name="customer";this.sex="boy" }
NewPeople.prototype.sex = "boy"

```


理想中的完美設定 
分成私有屬性與私有方法、公開屬性與公開方法
1.

# 討論與問題
* [[有無辦法在有return的狀況下，在外部新增方法?]]