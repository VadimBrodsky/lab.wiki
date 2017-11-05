## Maintainable Code

- Readable
- Consistent
- Predictable
- Looks like its written by the same person
- Documented


### Callback Pattern

```javascript
function doSomething(callback) {
  // do something
  callback(param);
}
```

Can optionally pass the callback object:

```javascript
function findNodes(callback, callbackObj) {
  if (typeof callback === 'function') {
    callback.call(callbackObj, found);
  }
  // or if callback is a string
  if (typeof callback === 'string') {
    callback = callbackObj[callback];
    callback.call(callbackObj, found);
  }
}
```


### Closure Pattern

```javascript
function counter() {
  let count = 0;
  // closes over the parent function
  return () => count =+ 1
}
```


### Lazy Function Definition Pattern

```javascript
let scareMe = () => {
  console.log('Boo!');
  scareMe = () => console.log('Double boo!');
};
```


### Self Invoking Function Pattern

```javascript
(() => console.log('do it'))();

// pass parameters into an IIFE
((global) => console.log(`do it in ${global}`))(window);
```


### Self Invoking Object Pattern

```javascript
({
  something: 'something',
  init() {
    console.log('this is like an IIFE, but worse');
    return this;
  }
}.init());
```

### Load Time Branching Pattern

```javascript
const utils = {
  addListener: null,
  removeListener: null,
};

if (window.addEventListener) {
  utils.addListener = (el, type, fn) => el.addEventListener(type, fn, false);
  utils.removeListener = (el, type, fn) => el.removeListener(type, fn, false);
} else if (document.attachEvent) {
  utils.addListener = (el, type, fn) => el.attachEvent('on' + type, fn);
  utils.removeListener = (el, type, fn) => el.detachEvent('on' + type, fn);
} else {
  utils.addListener = (el, type, fn) => el['on' + type] = fn;
  utils.removeListener = (el, type, fn) => el['on' + type] = null;
}
```


