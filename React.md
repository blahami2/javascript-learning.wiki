# Quick start

```js
// import logo from "./logo.svg";
import "./App.css";

function MyButton() {
  return <button>I'm a button</button>;
}

function App() {
  return (
    <div className="App">
      <header className="App-header">
        <p>Welcome to my app</p>
        <MyButton />
      </header>
    </div>
  );
}

export default App;
```

* `export default App;` - `App` function is imported by default when the whole file is imported via `import App from './App.js';`, see more details here [import-export | javascript.info](https://javascript.info/import-export)

## Component

* a representation of an UI object
* can be `null`!
* can be defined either by function or by class extending `react.Component`
* is a pure function
  * It minds its own business. It does not change any objects or variables that existed before it was called.
  * Same inputs, same output. Given the same inputs, a pure function should always return the same result.

## Strict mode

* wrapping a root component in strict mode makes all it's children being called twice - to find issues should some component not be idempotent
  ```js
  <React.StrictMode>
    <App />
  </React.StrictMode>
  ```

## Component design

1. break the UI into a component hierachy
   * use SRP (Single Responsibility Principle)
2. build static version
   * just wrap html elements in components and nest them together
   * make use of `props` (see below)
3. find the minimal but complete representation of UI state
   * keep it DRY (Don't Repeat Yourself)
   * distinguish between static data, dynamic data you need to keep and dynamic data you can compute on-demand using the data you already have
   * do these data represent state?
     * does it **remain unchanged** over time? If so, it **isn't** state
     * is it **passed from a parent** via props? If so, it **isn't** state
     * can you **compute it** based on existing state or props in your component? If so, it **isn't** state
     * everything else is probably state
4. identify where your state should live
   1. identify every component tthat renders something based on that state
   2. find their closest common parent component
      * put that state directly into their common parent OR
      * put it above their common parent OR
      * create a new component solely for holding the state, put the components inside that new parent component
5. add inverse data flow
   * add callback methods
6. read more on [Thinking in React | React Docs](https://beta.reactjs.org/learn/thinking-in-react)


## Props

* properties of a component are the only way of passing data into it
* they are not always static! But they are defined from the outside and re-rendered if different ones are provided (they are immutable in a context of single call)
* the following is equivalent:
  ```js
  function Avatar({ person, size }) {
    // ...
  }
  ```
  ```js
  function Avatar(props) {
    let person = props.person;
    let size = props.size;
    // ...
  }
  ```
  * it's called **"destructuring"**
* props can also have default values
  ```js
  function Avatar({ person, size = 100 }) {
    // ...
  }
  ```
* keyword `children` accepts children of the component, see example
  ```js
  function Card({ children, title }) {
    return (
      <div className="card">
        <h1>{title}</h1>
        {children}
      </div>
    );
  }
  // ...
  export default function Profile() {
    return (
      <div>
        <Card title="Photo">
          <img
            className="avatar"
            src="https://i.imgur.com/OKS67lhm.jpg"
            alt="Aklilu Lemma"
            width={100}
            height={100}
          />
        </Card>
        <Card title="About">
          <p>Aklilu Lemma was a distinguished Ethiopian scientist who discovered a natural treatment to schistosomiasis.</p>
        </Card>
      </div>
    );
  }
  ```

## Hooks

* use component React features
* can only be called at the top level of components
* [Hooks | Docs | reactjs](https://beta.reactjs.org/apis/react)

## Ready components

* [Material UI | mui.com](https://material-ui.com/) - Material design by Google
* [Chakra UI | chakra-ui.com](https://chakra-ui.com/) - OpenSource project for React components

## Convertors

* [HTML to JSX](https://transform.tools/html-to-jsx)


# Sources

* [Quick Start | Learn | reactjs](https://beta.reactjs.org/learn)