在使用到图表的时候，会发现打包后的文件特别大。是由于图表库本身比较大，这样会影响页面的加载效率。

可以通过 CDN 的方式加载图表库，在打包时排除掉对应的图标库。

## 步骤1. 配置 webpack 打包排除项

项目根目录下创建 `.webpackrc.js` 文件，如果已存在则跳过。

```js
module.exports = {
  // 其他配置
  externals: {
    'bizcharts': 'BizCharts'
  }
}
```

说明：key 表示依赖包名，如： `bizcharts`。 value 表示引用 CDN 后的全局变量名，如: `BizCharts`.
> 参考： https://github.com/alibaba/BizCharts

## 步骤2. 将 CDN 文件添加到  `public/index.html`  模板中

推进使用 `<script src="https://cdn.jsdelivr.net/npm/bizcharts/umd/BizCharts.min.js"></script>`

修改后的 html 文件如下：

```html
<!DOCTYPE html>
<html>

<head>
  <meta charset="utf-8" />
  <meta http-equiv="x-ua-compatible" content="ie=edge,chrome=1">
  <link rel="icon" type="image/png" href="https://img.alicdn.com/tps/TB1kBU7NpXXXXXLXXXXXXXXXXXX-160-160.png">
  <meta name="viewport" content="width=device-width">
  <title>ICE Design Lite</title>
</head>

<body>
  <div id="ice-container"></div>
<% if (NODE_ENV === 'production') { %>
  <script src="https://g.alicdn.com/code/npm/??react/16.2.0/umd/react.production.min.js,react-dom/16.2.0/umd/react-dom.production.min.js"></script>
<% } else { %>
  <script src="https://g.alicdn.com/code/npm/??react/16.2.0/umd/react.development.js,react-dom/16.2.0/umd/react-dom.development.js"></script>
<% } %>
  <script src="https://cdn.jsdelivr.net/npm/bizcharts/umd/BizCharts.min.js"></script>
</body>

</html>
```