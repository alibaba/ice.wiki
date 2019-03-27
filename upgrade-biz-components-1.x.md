
## 业务组件升级依赖的基础组件到 1.x

如果项目需要升级基础组件 1.x，需要完成下面这几件事情：

1. 项目自身代码完成升级
2. 项目依赖的官方业务组件完成升级
3. 如果项目有自己开发的业务组件，需要同时完成业务组件的升级

本文就来介绍第三种情况的升级方案，本质上跟升级项目代码很相似：

### dev/build 命令从 ice-devtools 迁移到 ice-scripts

> 如果 npm scripts 里的 start/build 命令使用的既不是 ice-devtools 也不是 ice-scripts，请联系 ICE 团队协助迁移

```bash
tnpm i -g ice-scripts
```

更改 package.json

```diff
"scripts": {
-  "start": "ice-devtools start",
+  "start": "ice start",
-  "build": "ice-devtools build",
+  "build": "ice build",
   "prepublishOnly": "npm run build"
}
```

### 升级 React 15 -> 16

package.json 

```json
"peerDependencies": {
  "react": "^16.5.0"
  // src 依赖了 react-dom 的话这里加下 react-dom
},
"devDependencies": {
  "react": "^16.5.0",
  "react-dom": "^16.5.0"
}
```

### 规范 package.json 里的字段

增加 stylePath 字段：

```json
{
   "main": "lib/index.js",
+  "stylePath": "style.js"
}
```

files 增加 build 目录：

```json
{
  "files": ["lib/", "demo/", "build/"]
}
```

### 基础组件升级到 1.x

- 将 package.json 里以及代码里依赖的 @icedesign/base 替换成 @alifd/next，版本 ^1.13.0
- 按照[基础组件 API 变更](https://github.com/alibaba/ice/wiki/base-components-upgrade)逐步进行升级

### 依赖的业务组件升级指南

如果是官方提供的业务组件，请按照[业务组件版本映射表](https://github.com/alibaba/ice/wiki/biz-components-version)对组件进行版本更换即可。

### 升级大版本然后发布



