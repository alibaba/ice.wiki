# 0.x 与 1.x 问题汇总及升级引导

因为一些历史原因，我们有两份基础组件：

- `@icedesign/base`: 基础组件 0.x 版本
- `@alifd/next`: 基础组件 1.x 版本

虽然包名不同，但本质上都是同一份组件体系 [next](https://github.com/alibaba-fusion/next) 的不同版本，1.x 版本的组件带来了大量的新特性，于此同时 0.x 版本的组件目前只做 bugfix 不再做功能的迭代，因此为了业务能尽量减轻历史包袱，这里整理一份 0.x 与 1.x 的差异以及升级指南。

## 业务选择

### 新项目直接基于 1.x

飞冰的官方物料（组件/区块/模板）都会发布基于 1.x 的新版本，因此新项目直接基于 1.x 即可

### 老项目升级 1.x

参考下文的升级指南

### 老项目 1.x&0.x 共存

如果是 0.x 的项目，暂时没有精力升级，但是又需要使用 1.x 的部分组件，那么推荐该方案，**注意这个方案可能会有一些隐藏问题，如果遇到了，请反馈给 ICE 团队。**

因为两个版本组件的 class 是一样的，因此 1.x 和 0.x 混用最大的问题是组件样式冲突，我们在工程上支持将 1.x 即 `@alifd/next` 组件的 className 改掉，避免冲突问题：

首先在项目的入口代码处通过 `ConfigProvider` 将所有组件 jsx 里的 prefix 改掉，prefix 尽量跟文档保持一致使用 `nextfd-`：

```js
import { ConfigProvider } from '@alifd/next';

class App extends React.Component {
    render() {
        return (
            <ConfigProvider prefix="nextfd-"> // 指定 prefix 
               // some code...
            </ConfigProvider>
        );
    }
}
```

然后通过工程配置将样式里的代码改掉（需要跟上面保持一致）：

```json
// package.json
{
	"themeConfig": {
     	"nextPrefix": "nextfd-"
	}
}
```

然后重新 dev/build 即可。

## 升级指南

### 基础组件 0.x -> 1.x 升级指南

- 将依赖 `@icedesign/base` 替换成 `@alifd/next`
- [基础组件 API 变更](https://github.com/alibaba/ice/wiki/base-components-upgrade)
- 1.x 组件文档：https://fusion.design/component/button

### 站点组件文档

正在进行中，预计 1.14 支持 0.x/1.x 版本切换

### 官方区块

升级中，预计 1.14 完成，Iceworks 里添加官方区块时根据项目依赖的基础组件版本来选择对应的区块版本

### 官方模板

升级中，预计 1.20 左右完成

### 主题包升级指南

主题包用于定制组件的样式，如果之前 package.json 里配置了 theme 字段，请将 `@icedesign/skin` 替换成 `@icedesign/theme`

### 业务组件升级指南

此处除了 Layout 组件以外，其他业务组件没有 API 的变更，只需要替换版本即可。

0.x&1.x 对应的组件版本如下面的表格所示。注意：1.x 的组件目前发布在 npm next tag 上，等全量升级完成后会转移到 latest 上，因此目前想安装 1.x 的版本需要执行命令 `npm i @icedesign/container@next`


|  业务组件名称  |  `@icedesign/base`  | `@alifd/next` |备注|
|--------------|---------------------|---------------|----|
|balloon-confirm|  0.1.x  | 1.x ||
| container    |    0.1.x | 1.x ||
| data-binder  | 0.1.x    | 1.x ||
|ellipsis  | 0.1.x    | 1.x ||
|label     | 0.1.x    | 1.x ||
|layout     | 0.1.x    | 1.x | API 有变更，[MR](https://github.com/alibaba/ice/pull/1281)|
|notifacation| 0.2.x    | 1.x ||
|panel     | 0.1.x    | 1.x ||
|qrcode    | 0.1.x    | 1.x ||
|title    | 0.1.x    | 1.x ||
|foundation-symbol| 0.1.x | 1.x ||
|styled-menu| 0.1.x | 1.x |不推荐使用，用 Nav 替换|
| dynamic-icon | 兼容    | - |
| form-binder  | 兼容      | - |
|img           | 兼容   | - |
|ajax          |  兼容      |   | 建议切换到 axios |
|staff-selector|  0.5.x | 1.x | |
|text-edit|  0.3.x | 1.x | |
|address       |        |    | 升级中|
