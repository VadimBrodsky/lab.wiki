### Framework for developing a React App

1. Break the app into components
2. Build a static version of the app
3. Determine in which component each piece of state should live
4. Hard-code initial states
5. Add inverse data flow
6. Add server communication


### Criteria to determine if data should be stateful:

Represent state with as few data points as possible, [Thinking in React](https://facebook.github.io/react/docs/thinking-in-react.html).

1. Is it passed in from a parent via props? If so, it is probably isn't state.
2. Does it change over time? If not, it is probably isn't state.
3. Can you compute it based on any other state or props in your component? If so, it is not state.


### Determine in which component each piece of state should live

For each piece of state:

- Identify every components that renders something based on that state
- Find a common owner component, a single components above all the components that need the sate in the hierarchy
- Either the common owner or another component higher up in the hierarchy should own the state
- If you can't find a component where it make sense to own the state, create a new component to simply for simply holding the state and add it somewhere in the hierarchy above the common owner component.


### ReactDom

```javascript
// render accepts a third, callback argument
ReactDOM.render(reactElement, mountPoint, function cb() {
 // The React app has been rendered / updated
});
```


### JSX

JavaScript Syntax Extension is syntactic sugar around `React.createElement`.

```javascript
const Message = props => (<div>{props.text}</div>);
const reactComponent = (<Message text="Hello world" />);

// transpiles to:
var Message = function Message(props) {
  return React.createElement(
    "div",
    null,
    props.text
  );
};
var reactComponent = React.createElement(Message, { text: "Hello world" });
```

JSX boolean attributes:
```javascript
<input name='Name' disabled={true} />
```

JSX comments:
```javascript
let userLevel = 'admin';
{/*
  Show the admin menu of the userLevel is 'admin'
*/}
{userLevel === 'admin' && <AdminMenu />}
```

JSX spread syntax:
```javascript
const props = { msg: 'Hello', recipient: 'World' };
<Component {...props} />
```

JSX Gotchas:
```javascript
// className instread of class
<div className='box'></div>

// htmlFor instread of for
<label htmlFor='email'>Email</lable>
<input name='email' type='email' />

// html entities and emoji
// use UTF8 and Unicode directly in JS
<ul>
  <li>phone: {'\u0260e'}</li>
  <li>star: {'\u2606'}</li>
  <li>dolphin: {'\udD83D\uDC2C'}</li>
</ul>

// need to preprent data- only to native dom attributes
<div className='box' data-dismissible={true} />
<Message dismissible={true} />

// aria attributes are supported, prepended by aria-
<div aria-hidden={true} />
```
