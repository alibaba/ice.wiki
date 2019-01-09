# 基础组件 0.x 与 1.x 问题汇总及升级引导

因为一些历史原因，我们有两份基础组件：

- `@icedesign/base`: 基础组件 0.x 版本
- `@alifd/next`: 基础组件 1.x 版本

虽然包名不同，但本质上都是同一份组件体系 [next](https://github.com/alibaba-fusion/next)，在实际业务里尽量避免两份基础组件的同时使用，这会带来 bundle 过大样式相互影响之类的问题。

## 主题包

@icedesign/skin 替换成 @icedesign/theme

## 业务组件

如果你的业务里使用的是 `@icedesign/base`，那应当避免同时使用 `@alifd/next`，反之亦然。我们每一个业务组件都基于 `@alifd/next` 做了一次升级，为了避免混用，这里整理不同基础组件对应的业务组件版本：

注意：已升级的组件目前发布在 next tag，等全量升级完成后会转移到 latest 上，因此目前想安装 1.x 的版本需要执行命令 `npm i @icedesign/container@next`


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
|foundation-symbol| 0.1.x | 1.x |不推荐使用|
|styled-menu| 0.1.x | 1.x |不推荐使用，用 Nav 替换|
| dynamic-icon | 兼容    | - |
| form-binder  | 兼容      | - |
|img           | 兼容   | - |
|ajax          |        |   | 升级中，不推荐使用，切换到 axios |
|staff-selector|        |    | 升级中|
|address       |        |    | 升级中|