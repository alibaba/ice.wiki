使用 https://github.com/webpack-contrib/webpack-bundle-analyzer 分析 bundle 依赖：

### 安装依赖

```bash
tnpm install --save-dev webpack-bundle-analyzer
```

### 配置 webpackrc

```js
// .webpackrc.js
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin;

module.exports = (context) => {
  const { webpack } = context;

  return {
    plugins: [
      new BundleAnalyzerPlugin()
    ]
  };
};
```

### 执行命令

执行 `npm run build` 构建结束后会打开一个页面：

![](https://img.alicdn.com/tfs/TB1MiPADMHqK1RjSZJnXXbNLpXa-1441-795.png)
