<details>
  <summary>这里是下拉</summary>
  
  ```
var g = gen();
var result = g.next();
result.value.then(function(data){
  return data.json();
}).then(function(data){
  g.next(data);
});
```
</details>
