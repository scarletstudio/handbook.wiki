# Tutorials

For a formal introduction to modern JavaScript features, check out [the documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript) on MDN.

# Examples

## Optional Chaining

Try to access a key of an object and get `undefined` instead of an error if it does not exist.

```js
const obj = { color: 'red' }
console.log(obj?.color)  // 'red'
console.log(obj?.fontSize)  // undefined