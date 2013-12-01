**使用 delete 刪除物件的 "屬性" 及 "方法"**
> 使用 delete 去刪除物件內的屬性及方法, 並不會刪除到物件原型內原有的屬性及方法.

**附上JS code.**
```
  Object.prototype.name = 'Terry_in_prototype';
  var obj = { 'name' : 'Terry' };

  console.log(obj.name);  //Terry
  delete obj.name;
  console.log(obj.name);  //Terry_in_prototype

  //在 delete 一次
  delete obj.name;
  console.log(obj.name);  //Terry_in_prototype
```