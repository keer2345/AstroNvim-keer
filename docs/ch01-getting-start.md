# Getting Start
## 参考
- [alex289/astronvim_config](https://github.com/alex289/astronvim_config)
- [30分钟打造 AI 编程神器](https://zhuanlan.zhihu.com/p/1994127486221575639)
## 核心功能
- 文件浏览器 [neo-tree](https://github.com/nvim-neo-tree/neo-tree.nvim)
- 自动补全 [Blink.cmp](https://github.com/saghen/blink.cmp)
- Git集成 [Gitsigns](https://github.com/lewis6991/gitsigns.nvim)
- 状态行与缓冲区管理 [Heirline](https://github.com/rebelot/heirline.nvim)
- 终端集成 [Toggleterm](https://github.com/akinsho/toggleterm.nvim)
- 语法高亮 [Treesitter](https://github.com/nvim-treesitter/nvim-treesitter)

## 系统要求
在 Arch Linux 下安装必需项：
- Neovim
- Nerd Fonts（如 `ttf-hack-nerd`）
- `tree-sitter-cli`
- `ripgrep`
- `python`
- `node`

可选工具：
- `lazygit`
- `bottom`

## 设置
### LSP, Language parser, Debugger
- LSP `:LspInstall pyright`
- Language parser `:TSInstall python`
- Debugger `:DapInstall python`
### 插件管理
- `:Lazy`
- `:Lazy check`（`<Leader>pu`）：检查插件更新
- `:Lazy update`（`<Leader>pU`）：应用待更新的插件
- `:Lazy sync`（`<Leader>pS`）：更新并清理插件
- `:Lazy clean`：移除已禁用或未使用的插件
- `:AstroUpdate`（`<Leader>pa`）：更新 Lazy 插件、Treesitter 解析器和 Mason 包
