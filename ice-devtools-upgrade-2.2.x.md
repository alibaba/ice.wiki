# 物料预览&构建 升级

ice-devtools@2.2.0 带来了两个巨大变化：

- 支持 Vue 物料：支持 vue 的物料模板（未来可以支持其他模板），基于此，ice-devtools 不再关心构建的事情，因此原有 React 区块/业务组件通过 `ice-devtools start/build` 启动物料预览及构建的方式将不再维护，而由 `ice-scripts` 承担
- 增加了物料仓库自定义模板的功能

**这是两个比较大的变更，我们强烈建议业务升级。**

## 新增 .template 目录支持自定义模板

初始目录可以直接复制这个 https://github.com/alibaba/ice/tree/master/templates/ice-react-material-template/template

增加之后就可以自己改 `.template` 了，后续 `idev add block/component` 都会从这里添加。

## 原有区块升级

开发构建工具由 ice-devtools 迁移到 ice-scripts：

### 1. 增加构建入口文件 `demo/`

```bash
cd blocks/ExampleBlock
mkdir demo & cd demo
touch index.html index.js
```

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

### 2. 安装依赖

```bash
npm install react-dom --save-dev
npm install ice-scripts -g
```

### 3. 更新 package.json

修改 package.json 的 `start` 和 `build` 字段如下

``` json
  "scripts": {
    "start": "ice dev",
    "build": "ice build",
    "screenshot": "ice-devtools screenshot",
    "prepublishOnly": "npm run build && npm run screenshot"
  }
```

## 组件升级

开发构建工具由 ice-devtools 迁移到 ice-scripts：

### 1. 更新 package.json

修改 package.json 的 `start` 和 `build` 字段如下

``` json
  "scripts": {
    "start": "ice dev",
    "build": "ice build",
    "prepublishOnly": "npm run build"
  }
```

### 2. 安装依赖

```bash
npm install ice-scripts -g
```
