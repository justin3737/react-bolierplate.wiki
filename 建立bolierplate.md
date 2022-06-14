
### Step 1: 參考文章建立樣板
https://dev.to/riddhiagrawal001/create-react-app-without-create-react-app-2lgd


### Step 2: 升級到react 18
- 2-1. 修改import ReactDOM

```javascript
//from
import ReactDOM from 'react-dom';

//to
import ReactDOM from 'react-dom/client';
```

- 2-2. 修改 ReactDOM.render()

```javascript
// from
ReactDOM.render(<App />, document.getElementById('root'));

// to
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);
``` 

### Step 3: Code Split
- https://medium.com/frochu/%E6%B7%BA%E8%AB%87%E5%A4%A7%E5%9E%8B-react-%E5%B0%88%E6%A1%88%E7%9A%84-code-splitting-8a258a13ac67
- https://papan01.com/archives/2019-12-20-code-splitting
