# Iceworks 自定义编辑器

Iceworks 默认内置了 VSCode、SublimeText、Atom、WebStorm 等，没法覆盖所有用户的编辑器选择。

或者安装是绿色版的编辑器，Iceworks 无法查找到的，也可通过自设置自定义编辑器启动脚本。

## 1. 首先系统环境中存在对应的编辑器启动脚本

可以通过命令行唤起编辑器

- Sublime Text 设置方法：https://www.sublimetext.com/docs/3/osx_command_line.html
- VSCode 设置方法： https://code.visualstudio.com/docs/editor/command-line

### VSCode 快捷设置方法
--------
mac `command+shift+p` win `ctrl+shift+p` 命令面板中输入 `command` 选中回车即可

![](https://img.alicdn.com/tfs/TB1FOXsb3HqK1RjSZFgXXa7JXXa-608-354.png)
--------

> 其他编辑器请自行搜索配置方法

配置完成后，能在系统命令行内启动。

以为 VSCode 为例：

```bash
cd home/project
code ./
```

能打开编辑器后，则表示配置成功。

## 2. 修改 Iceworks 里的设置

进入 设置 -> 通用 -> 编辑器 选择【自定义编辑器启动脚本】

输入启动脚本 `code ${cwd}`

![](https://img.alicdn.com/tfs/TB13f8Xv_mWBKNjSZFBXXXxUFXa-627-271.png)

`${cwd}` 表示项目路径，在启动时会替换掉。

同理如果是 Sublime Text 则设置为  `subl ${cwd}`

----------------

如果你的启动脚本带有参数例如： `myeditor --project ./`， 则脚本为 `myeditor --project ${cwd}`



