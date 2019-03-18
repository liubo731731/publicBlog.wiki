`var g = gen();`

`var result = g.next();`

`result.value.then(function(data){`
  `return data.json();`
`}).then(function(data){`
 ` g.next(data);`
`});`