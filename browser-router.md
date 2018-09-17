# 修改项目 Router 类型为 BrowserRouter

## 修改配置

1. 创建 `.webpackrc.js` 文件

```js
module.exports = {
  devServer: {
    historyApiFallback: true  // 当使用 HTML5 History API 时，任意的 404 响应都可能需要被替代为 index.html
  }
};
```

## 修改 `router.jsx` 

将 `HashRouter` 修改为 `BrowserRouter`

```diff
-import { HashRouter as Router } from 'react-router-dom';
+import { BrowserRouter as Router } from 'react-router-dom';
```