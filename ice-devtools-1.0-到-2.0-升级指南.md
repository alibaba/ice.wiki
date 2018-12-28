## 概述

从 ice-devtools 1.0 到 2.0 ，存在以下差异：

- 启动本地服务
  - 在 2.0 中，需要到每个物料目录下 npm start 开始开发
- 生成物料
  - 在 2.0 中，使用 npm run generate 来生成物料数据
- 发布物料，在 2.0 中内置了
  - npm run sync 命令，来同步物料源数据到 fusion
  - npm run sync-unpkg 命令，来同步物料源数据到 unpkg
- 目录结构不一样
  - 一个仓库只支持一种物料形式，例如 react 或 vue
- vue 的物料开发流程暂未支持
- layout 的物料开发流程暂未支持

## 升级

可以修改以下点，来适配到 2.0 版本：

### 根目录下的 package.json

1. 删除 materials 字段，增加：

```
  "materialConfig": {
    "type": "react"
  }
```

2. 修改 scripts 配置为：

```
{
    "deploy": "npm run generate && npm run sync",
    "generate": "ice-devtools generate",
    "sync": "ice-devtools sync",
    "sync-unpkg": "ice-devtools sync-unpkg",
    "lint": "npm run lint:nofix -- --fix",
    "lint:nofix": "eslint --cache --ext .js --ext .jsx ./"
  }
```

3. 删除 devDependencies 中的 ice-devtools ， 并重装依赖

### 每个物料的 package.json 

调整 scripts 配置为：
```json
  "scripts": {
    "start": "ice-devtools start",
    "build": "ice-devtools build",
    "screenshot": "ice-devtools screenshot",
    "prepublishOnly": "npm run build && npm run screenshot"
  }
```

### 目录结构修改

去掉 react-materials 这个文件夹，将内部的文件夹上提到外层，如下形式：

```
my-materials/
    │
    ├── blocks                      // 区块
    │      └── Greeting
    │
    ├── scaffolds                   // 脚手架模板
    │      └── lite
    │
    ├── .editorconfig
    ├── .eslintignore
    ├── .eslintrc
    ├── .gitignore
    ├── .prettierignore
    ├── .prettierrc
    ├── LICENSE
    ├── README.md
    └── package.json
```