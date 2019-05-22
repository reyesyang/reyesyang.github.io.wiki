参考：https://wsvincent.com/javascript-parseint-map/

```javascript
let ids = ["17076080","88577460","88577864","88578134","88641195","89286706","89346737"]
ids.map(parseInt)
# => [17076080, NaN, NaN, NaN, NaN, NaN, NaN]

ids.map(id => parseInt(id))
# => [17076080, 88577460, 88577864, 88578134, 88641195, 89286706, 89346737]

ids.map(Number)
# => [17076080, 88577460, 88577864, 88578134, 88641195, 89286706, 89346737]
```




