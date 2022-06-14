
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

明確第三方庫 chunk
將你的代碼拆分成公共代碼和應用代碼。

```javascript
entry: {
  vendor: ["jquery", "other-lib"],
  app: "./entry"
},
plugins: [
  new webpack.optimize.CommonsChunkPlugin({
    name: "vendor",
    // filename: "vendor.js"
    // (給 chunk 一個不同的名字)

    minChunks: Infinity,
    // (隨著 entry chunk 越來越多，
    // 這個配置保證沒其它的模塊會打包進 vendor chunk)
  })
]
```

```javascript
<script src="vendor.js" charset="utf-8"></script>
<script src="app.js" charset="utf-8"></script>
```
- https://pjchender.dev/webpack/note-webpack/#%E4%BB%A3%E7%A2%BC%E5%88%86%E9%9B%A2code-splitting
- [明確第三方庫chunk](https://www.webpackjs.com/plugins/commons-chunk-plugin/#%E6%98%8E%E7%A1%AE%E7%AC%AC%E4%B8%89%E6%96%B9%E5%BA%93-chunk)
- https://medium.com/frochu/%E6%B7%BA%E8%AB%87%E5%A4%A7%E5%9E%8B-react-%E5%B0%88%E6%A1%88%E7%9A%84-code-splitting-8a258a13ac67
- https://papan01.com/archives/2019-12-20-code-splitting


### Others: Webpack - 省略 LICENSE.txt 文件的創建
https://stackoverflow.com/questions/64818489/webpack-omit-creation-of-license-txt-files

