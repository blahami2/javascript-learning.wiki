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

# Sources

- [Quick Start | Learn | reactjs](https://beta.reactjs.org/learn)