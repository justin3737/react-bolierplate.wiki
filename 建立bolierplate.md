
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

### Step 3: Code Splitting
- [Pjchender 代碼分離](https://pjchender.dev/webpack/note-webpack/#%E4%BB%A3%E7%A2%BC%E5%88%86%E9%9B%A2code-splitting)
- [淺談大型 React 專案的 Code Splitting](https://medium.com/frochu/%E6%B7%BA%E8%AB%87%E5%A4%A7%E5%9E%8B-react-%E5%B0%88%E6%A1%88%E7%9A%84-code-splitting-8a258a13ac67)
- [Code Splitting:使用Webpack與React](https://papan01.com/archives/2019-12-20-code-splitting)


### Step 4: [加入 ESlint: Airbnb](https://blog.epoch.tw/2021/12/18/%E5%9C%A8-JavaScript-%E5%B0%88%E6%A1%88%E4%BD%BF%E7%94%A8-ESLint-%E5%88%86%E6%9E%90%E5%B7%A5%E5%85%B7%E4%B8%A6%E5%A5%97%E7%94%A8-Airbnb-%E7%A8%8B%E5%BC%8F%E7%A2%BC%E9%A2%A8%E6%A0%BC/)


### Others: 
#### Webpack - 省略 LICENSE.txt 文件的創建
https://stackoverflow.com/questions/64818489/webpack-omit-creation-of-license-txt-files

#### Code Splitting 踩坑
在 Webpack v4 之後，移除了 CommonsChunkPlugin，採用 optimization.splitChunks。