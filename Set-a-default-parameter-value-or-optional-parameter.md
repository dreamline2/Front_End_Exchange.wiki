```
function foo(a, b)
 {
   a = typeof a !== 'undefined' ? a : 42;
   b = typeof b !== 'undefined' ? b : 'default_b';
   console.log('a:'+a+';b:'+b)
 }
```

如果遇到可選參數，不傳任何值下undefined

