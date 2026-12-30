# Theme
## 主题模式切换
```vim
" 切换到深色主题
:colorscheme astrodark
" 切换到浅色主题
:colorscheme astrolight
```
## 添加主题
`lua/community.lua`:
```lua
-- if true then return {} end -- WARN: REMOVE THIS LINE TO ACTIVATE THIS FILE

---@type LazySpec
return {
  "AstroNvim/astrocommunity",
  { import = "astrocommunity.pack.lua" },
  -- import/override with your plugins folder

  { import = "astrocommunity.colorscheme.catppuccin" },
  { import = "astrocommunity.colorscheme.gruvbox-nvim" },
  { import = "astrocommunity.colorscheme.dracula-nvim" },
  { import = "astrocommunity.colorscheme.cyberdream-nvim" },
  { import = "astrocommunity.colorscheme.zenbones" },
}
```
## 设置主题
`lua/plugins/astroui.lua`:
```lua
-- if true then return {} end -- WARN: REMOVE THIS LINE TO ACTIVATE THIS FILE

---@type LazySpec
return {
  "AstroNvim/astroui",
  ---@type AstroUIOpts
  opts = {
    -- change colorscheme
    -- colorscheme = "astrodark",
    -- colorscheme = "catppuccin",
    -- colorscheme = "zenbones",
    -- 同系列变体：zenburned（最像经典 zenburn）、forestbones、nordbones、
    -- rosebones、tokyobones、zenwritten 等，改上面这一行即可切换
    -- colorscheme = "gruvbox",
    colorscheme = "dracula",
    -- colorscheme = "cyberdream",

    -- ...
  }
}
```
只保留一个 `colorscheme = "..."` 生效（当前为 `dracula`），切换后重启 Neovim；未在 `community.lua` 引入的配色需要先补上对应 `import`。
