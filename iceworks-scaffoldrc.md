在 Iceworks GUI 工具中操作项目（添加页面）是根据项目中的生成规则来完成的。

项目模板配置通过 `.iceworks/scaffoldrc.json` 文件来描述的。

一个基本的配置结构如下：

```bash
myProject/
  .iceworks
  ├── pageTemplate
  │   ├── [upperName].jsx.ejs
  │   ├── index.js.ejs
  │   └── index.scss.ejs
  └── scaffoldrc.json
```

## scaffoldrc.json 配置文件

```json
{
  "version": "0.1.0",
  "menuConfigFilePath": "${workspaceRoot}/src/menuConfig.js",
  "routerConfigFilePath": "${workspaceRoot}/src/routerConfig.js",
  "templates": {
    "pageFolder": "${workspaceRoot}/.iceworks/pageTemplate/"
  }
}
```

`${workspaceRoot}` 变量表示当前项目的路径


### menuConfigFilePath 指定 menuConfig 的文件地址

当在添加页面时向该文件添加一个菜单项

```diff
const asideMenuConfig = [
  {
    name: '主页',
    path: '/home',
    icon: 'home',
  },
+  {
+    name: 'Nav2',
+    path: '/page2',
+    icon: 'home',
+  },
];
export { headerMenuConfig, asideMenuConfig };
```


### routerConfigFilePath 指定 routerConfig 的文件地址

当在添加页面时向该文件添加一个路由项


```diff
+ import Page2 from './pages/Page2';
const routerConfig = [
  {
    path: '/',
    layout: HeaderAsideFooterLayout,
    component: Dashboard,
  },
+  {
+    path: '/page2',
+    layout: HeaderAsideFooterLayout,
+    component: Page2,
+  },
]
export default routerConfig;
```


### templates 项目模板文件

- `[upperName].jsx.ejs`

```js

import React, { Component } from 'react';
<%_ blocks.forEach(function(block) { _%>
import <%= block.className %> from '<%= block.path %>';
<%_ }); _%>

import './index.scss';

export default class <%= name %> extends Component {
  static displayName = '<%= name %>';

  constructor(props) {
    super(props);
    this.state = {};
  }

  render() {
    return (
      <div className="<%= name %>-page">
        <%_ blocks.forEach(function(block) { _%>
        <<%= block.className %> />
        <%_ }); _%>
      </div>
    );
  }
}

```

- `index.js.ejs`

```js
import <%= upperName %> from './<%= upperName %>';

export default <%= upperName %>;
```

- `index.scss.ejs`

```js
.<%= name %>-page {

}
```

#### pageFolder 页面文件内容

以文件夹的形式存在，文件后缀为 `.ejs` 使用的是 ejs 模板语法 https://www.npmjs.com/package/ejs

当新建页面时将 pageFolder 文件夹下的文件拷贝到 `src/pages/Page2` 下

> Page2 作为示例页面名

```bash
src/pages/Page2/
├── Page2.jsx
├── components  # 区块代码文件夹
│   └── ModelOverview  # 区块1
│       ├── ModelOverview.jsx
│       └── index.js
├── index.js
└── index.scss
```

在此过程中还会将选择的区块下载到  components 目录下。

Page2.jsx 文件，根据 `[upperName].jsx.ejs` 文件生成


#### 模板附加数据

```js
const templateData = {
  name: name,
  upperName: uppercamelcase(pageFolderName),
  blocks: [{
    className: '区块名-驼峰格式',
    name: '区块名',
    outputPath: '区块文件夹路径',
    path: '区块相对路径',
    srcPath: 'src 文件夹路径',
  }],
}
```

通过附加数据实际生成的文件内容经过 ejs 编译后

```js
import React, { Component } from 'react';
import ModelOverview from './components/ModelOverview';

import './index.scss';

export default class Page2 extends Component {
  static displayName = 'Page2';

  constructor(props) {
    super(props);
    this.state = {};
  }

  render() {
    return (
      <div className="Page2-page">
        <ModelOverview />
      </div>
    );
  }
}

```


