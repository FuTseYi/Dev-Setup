# Dev-Setup

个人开发环境配置与应用设置备份，用于在新设备上恢复常用偏好，或为后续自动化配置提供参考。

| 文件 | 用途 |
| --- | --- |
| [Vim 配置](.vimrc) | 启用语法高亮、行号和自动缩进 |
| [MacShot 恢复说明](macshot/README.md) | 查看设置摘要、导入步骤和更新备份的方法 |
| [MacShot 设置备份](macshot/macshot-settings-2026-12-29.json) | 2026-12-29 导出的偏好设置，供 MacShot 导入 |

## 试用 Vim 配置

在仓库根目录运行以下命令。它只对本次 Vim 会话加载仓库里的配置，打开空缓冲区，不会覆盖 `~/.vimrc`。

```sh
vim -Nu "$PWD/.vimrc" -i NONE -n
```

- `syntax on` 开启语法高亮。可输入 `:set filetype=python`，再试写几行 Python 代码。
- `set number` 在左侧显示行号。
- `set autoindent` 换行时沿用上一行的缩进。

按 Esc 后输入 `:q!` 并回车即可放弃试写内容。若要长期使用，先备份已有的 `~/.vimrc`，再将需要的配置行合并进去。
