# Theme
## 主题模式切换
```shell 
# 切换到深色主题
:colorscheme astrodark  
# 切换到浅色主题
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
    colorscheme = "gruvbox",

    -- ...

  }
}
```
