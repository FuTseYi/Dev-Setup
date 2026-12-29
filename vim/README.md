# 试用 Vim 配置

在仓库根目录运行以下命令。它只对本次 Vim 会话加载仓库里的 [Vim 配置](../.vimrc)，打开空缓冲区，不会覆盖 `~/.vimrc`。

```sh
vim -Nu "$PWD/.vimrc" -i NONE -n
```

- `syntax on` 开启语法高亮。可输入 `:set filetype=python`，再试写几行 Python 代码。
- `set number` 在左侧显示行号。
- `set autoindent` 换行时沿用上一行的缩进。

按 Esc 后输入 `:q!` 并回车即可放弃试写内容。若要长期使用，先备份已有的 `~/.vimrc`，再将需要的配置行合并进去。
