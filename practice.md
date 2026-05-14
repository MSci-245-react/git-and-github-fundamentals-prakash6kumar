# Prakash Kumar - Lab 1
Something I learned in Lecture 1 is how we have to use three equals signs (_===_) when doing comparisons. This is because _===_ checks both type and value, rather than just value with _==_.

## JavaScript code block
```javascript
const arr = []
arr == false // should be false, but will be true
arr === false // will be false
```
### Results:
```
true
false
```
## Differece between _null_ and  _undefined_ in JavaScript
- `null` is a value intentionally set to mean "no value"
- `undefined` is the default value when there is no value set yet. The value will be defined later.

