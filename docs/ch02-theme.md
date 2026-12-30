# Theme

## 当前主题

当前使用 `dracula`，在 `lua/plugins/astroui.lua` 中配置。`astrodark`、`astrolight` 是 AstroTheme 内置的深色/浅色主题。

## 临时切换

```vim
" 切换到指定主题（仅当前会话生效）
:colorscheme dracula
:colorscheme astrodark
:colorscheme astrolight
```

也可以按 `<Leader>ft`（Find themes）打开主题选择器预览并切换。

## 添加主题

在 `lua/community.lua` 中按需启用配色包。默认只启用 `dracula`，其余配色为避免占用启动/更新资源保持注释，需要时取消注释并重启 Neovim：

```lua
---@type LazySpec
return {
  "AstroNvim/astrocommunity",
  { import = "astrocommunity.pack.lua" },
  -- import/override with your plugins folder

  -- 当前启用 dracula；其他配色按需取消注释后重启 Neovim
  { import = "astrocommunity.colorscheme.dracula-nvim" },
  -- { import = "astrocommunity.colorscheme.catppuccin" },
  -- { import = "astrocommunity.colorscheme.gruvbox-nvim" },
  -- { import = "astrocommunity.colorscheme.cyberdream-nvim" },
  -- { import = "astrocommunity.colorscheme.zenbones" },
}
```

其他可选配色/变体：`catppuccin`、`gruvbox`、`cyberdream`，以及 zenbones 系列的 `zenburned`（最接近经典 zenburn）、`forestbones`、`nordbones`、`rosebones`、`tokyobones`、`zenwritten` 等。

> 提示：`zenbones` 社区包默认 `lazy = false`，启用后每次启动都会加载，并额外依赖 `lush.nvim`；不用时保持注释即可。

## 设置默认主题

编辑 `lua/plugins/astroui.lua`，将 `colorscheme` 改为已启用的配色名并重启 Neovim：

```lua
---@type LazySpec
return {
  "AstroNvim/astroui",
  ---@type AstroUIOpts
  opts = {
    -- change colorscheme
    -- 内置可选：astrodark / astrolight；其他配色需在 lua/community.lua 中启用
    colorscheme = "dracula",
    -- ...
  },
}
```

只保留一个 `colorscheme = "..."` 生效；未在 `community.lua` 中启用的配色需要先取消对应 `import` 的注释。
