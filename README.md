# AstroNvim Keer

**NOTE:** This is for AstroNvim v7+

Personal Neovim configuration based on [AstroNvim](https://github.com/AstroNvim/AstroNvim), forked from [AstroNvim/template](https://github.com/AstroNvim/template).

## 🛠️ Installation

#### Make a backup of your current nvim and shared folder

```shell
mv ~/.config/nvim ~/.config/nvim.bak
mv ~/.local/share/nvim ~/.local/share/nvim.bak
mv ~/.local/state/nvim ~/.local/state/nvim.bak
mv ~/.cache/nvim ~/.cache/nvim.bak
```

#### Clone the repository

```shell
# SSH
git clone git@github.com:keer2345/AstroNvim-keer.git ~/.config/nvim

# 或者 HTTPS
git clone https://github.com/keer2345/AstroNvim-keer.git ~/.config/nvim
```

#### Start Neovim

```shell
nvim
```

## 分支说明

- `main`：跟踪 AstroNvim v7 模板基线
- `dev`：个人配置开发分支
- `keer`：推送到远程的个人配置分支（当前与 `dev` 指向同一提交）

## Materials

- [入门说明](docs/ch01-getting-start.md)
- [主题配置](docs/ch02-theme.md)
- [AstroNvim Documentation with Setup](https://docs.astronvim.com/#-setup)
