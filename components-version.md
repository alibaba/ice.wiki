# 业务组件与项目依赖的基础组件版本不一致问题

因为一些历史原因，我们有两份基础组件：

- `@icedesign/base`: 基础组件 0.x 版本
- `@alifd/next`: 基础组件 1.x 版本

虽然包名不同，但本质上都是同一份组件体系 [https://github.com/alibaba-fusion/next]，在实际业务里尽量避免两份基础组件的同时使用，这会带来 bundle 过大样式相互影响之类的问题。

如果你的业务里使用的是 `@icedesign/base`，那应当避免同时使用 `@alife/next`，反之亦然。我们每一个业务组件都基于 `@alife/next` 做了一次升级，为了避免混用，这里整理不同基础组件对应的业务组件版本：


|  业务组件名称  |  `@icedesign/base`  | `@alife/next` |
|--------------|---------------------|---------------|
|balloon-confirm|  0.1.x  | 1.x |
| container    |    0.1.x | 1.x |
| data-binder  | 0.1.x    | 1.x |
|foundation-symbol| 0.1.x | 1.x |
|ellipsis  | 0.1.x    | 1.x |
|label     | 0.1.x    | 1.x |
|layout     | 0.1.x    | 1.x |
|notifacation| 0.2.x    | 1.x |
|panel     | 0.1.x    | 1.x |
|qrcode    | 0.1.x    | 1.x |
|title    | 0.1.x    | 1.x |
| dynamic-icon | 兼容    | - |
| form-binder  | 兼容      | - |
|img           | 兼容   | 1.x |