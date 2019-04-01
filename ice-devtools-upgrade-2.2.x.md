# 物料预览&构建 升级

从 ice-devtools 1.2.x 版本起，原有通过 `ice-devtools start/build` 启动物料预览及构建的方式，将不再维护，而由 `ice-scripts` 承担起 react 区块的预览逻辑。 这是为了更好扩展除 react 外的其他物料（例如 vue）

## 区块升级

原有的区块可以通过以下几步来进行升级

### 增加 demo 文件

1. 进入区块目录

```bash
cd blocks/ExampleBlock
```

2. 新增 demo 文件夹

3. 在 demo 目录下，新增文件： `index.html` 和 `index.js`

`index.html` 文件初始内容为：

```html
<!DOCTYPE html>
<html lang="zh-CN">
  <head>
    <meta charset="utf-8">
    <link rel="icon" href="https://img.alicdn.com/tps/TB1kBU7NpXXXXXLXXXXXXXXXXXX-160-160.png" type="image/x-icon">
    <link rel="shortcut icon" href="https://img.alicdn.com/tps/TB1kBU7NpXXXXXLXXXXXXXXXXXX-160-160.png">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
    <title>ICE BLOCK</title>
  </head>
  <body>
    <noscript>
      You need to enable JavaScript to run this app.
    </noscript>
    <div id="mountNode"></div>
  </body>
</html>

```

`index.js` 文件初始内容为：

```
import React from 'react';
import ReactDOM from 'react-dom'
import Block from '../src/index.js';

const mountNode = document.querySelector('#mountNode');
ReactDOM.render(
  <Block />,
  mountNode
);

```

### 3.安装依赖

```bash
npm install react-dom --save-dev
npm install ice-scripts -g
```

### 4.更新 package.json

修改 package.json 的 `start` 和 `build` 字段如下

``` json
  "scripts": {
    "start": "ice dev",
    "build": "ice build",
    "screenshot": "ice-devtools screenshot",
    "prepublishOnly": "npm run build && npm run screenshot"
  }
```

### 5.验证

执行 `npm start` 进行区块预览

执行 `npm run build` 进行区块构建

## 组件升级

组件可以通过以下几步来进行升级

### 1. 进入组件目录

```bash
cd blocks/ExampleComponent
```
### 2. 更新 package.json

修改 package.json 的 `start` 和 `build` 字段如下

``` json
  "scripts": {
    "start": "ice dev",
    "build": "ice build",
    "prepublishOnly": "npm run build"
  }
```
### 3. 安装依赖

```bash
npm install ice-scripts -g
```

### 4. 验证

执行 `npm start` 进行组件预览

执行 `npm run build` 进行组件构建