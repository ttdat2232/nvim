# my nvim config

Cấu hình Neovim cá nhân dùng [lazy.nvim](https://github.com/folke/lazy.nvim) để quản lý plugin.

- **Neovim**: yêu cầu `>= 0.11` (dùng `vim.lsp.config` / `vim.lsp.enable`), đã kiểm tra trên `v0.12.6`
- **Theme**: catppuccin (nền trong suốt)
- **Ngôn ngữ chính**: C# / .NET, Lua, web (HTML/CSS/JS/TS), Markdown

## Yêu cầu

| Thành phần | Ghi chú |
| --- | --- |
| Neovim `>= 0.11` | Bắt buộc |
| Git | Để lazy.nvim clone plugin |
| Terminal hỗ trợ Kitty graphics | Cho `image.nvim` (ảnh trong Markdown) |
| `dotnet` | Đặt tại `~/sdks/dotnet` (cấu hình cho `csharp_ls`) |
| `netcoredbg` | Debug C#, có thể cài qua Mason |
| Nerd Font | Hiển thị icon |
| Formatter | `stylua`, `csharpier`, `prettier` (cài qua Mason hoặc hệ thống) |

## Cài đặt

Sao lưu cấu hình cũ (nếu có), sau đó clone repo:

```sh
mv ~/.config/nvim ~/.config/nvim.bak
git clone git@github.com:ttdat2232/my-nvim-config.git ~/.config/nvim
nvim
```

Lần chạy đầu tiên, `init.lua` sẽ tự tải `lazy.nvim`, sau đó chạy:

```vim
:Lazy sync      " cài/cập nhật plugin
:Mason          " cài LSP, formatter, debugger (lua_ls, csharpier, stylua, netcoredbg...)
:TSUpdate       " cài parser treesitter
```

Các parser được khai báo trong `lua/plugins/treesitter.lua`:
`lua`, `c_sharp`, `html`, `javascript`, `css`, `scss`, `dockerfile`, `typescript`, `editorconfig`, `json`.

## Cấu trúc

```
.
├── init.lua                  # Bootstrap lazy.nvim, load opts/map/plugins
├── lazy-lock.json            # Khoá phiên bản plugin
└── lua
    ├── vim-opts.lua          # Options (tab 4 space, number, clipboard...)
    ├── vim-map.lua           # Keymap cơ bản
    └── plugins
        ├── cattppuccin.lua   # Colorscheme
        ├── completions.lua   # nvim-cmp + LuaSnip
        ├── debugging.lua     # nvim-dap, dap-ui, neotest (.NET)
        ├── diffview.lua      # Xem git diff
        ├── gitblamer.lua     # Blame inline
        ├── gitsigns.lua      # Git signs ở signcolumn
        ├── image.lua         # Hiển thị ảnh (Kitty)
        ├── lsp-config.lua    # Mason + LSP (csharp_ls, lua_ls)
        ├── lualine.lua       # Statusline
        ├── neotree.lua       # File tree
        ├── none-ls.lua       # Format on save (stylua/csharpier/prettier)
        ├── render-markdown.lua
        ├── telescope.lua     # Fuzzy finder
        └── treesitter.lua    # Syntax highlight/indent
```

## Plugin chính

- **UI**: catppuccin, lualine, neo-tree, render-markdown, image.nvim
- **Tìm kiếm**: telescope (+ ui-select)
- **LSP/Completion**: nvim-lspconfig, mason, nvim-cmp, LuaSnip, friendly-snippets
- **Format**: none-ls (stylua, csharpier, prettier)
- **Git**: gitsigns, blamer, diffview
- **Debug/Test**: nvim-dap, nvim-dap-ui, neotest + neotest-dotnet

## Keymap

Leader là `Space`.

### Di chuyển / chỉnh sửa

| Phím | Chức năng |
| --- | --- |
| `J` / `K` (visual) | Di chuyển dòng được chọn xuống/lên |
| `n` / `N` | Tìm kiếm và căn giữa màn hình |
| `<C-h/j/k/l>` | Chuyển cửa sổ |
| `<C-\>` | Split dọc |
| `<C-s>` | Lưu file |
| `<C-z>` | Undo |
| `<C-w>` | Đóng cửa sổ |
| `<C-e>` | Mở/đóng neo-tree |
| `<leader>p` (visual) | Paste không ghi đè register |

### Telescope

| Phím | Chức năng |
| --- | --- |
| `<leader><leader>` | Tìm file |
| `<leader>fg` | Live grep |

### LSP

| Phím | Chức năng |
| --- | --- |
| `K` | Hover documentation |
| `gd` | Go to definition |
| `gr` | Tìm references (Telescope) |
| `<leader>ca` / `<M-Enter>` | Code action |
| `<F2>` | Rename symbol |
| `<leader>gf` | Format document |

### Git

| Phím | Chức năng |
| --- | --- |
| `<leader>gd` | Mở Diffview |
| `<leader>gc` | Đóng Diffview |

### Debug (.NET)

| Phím | Chức năng |
| --- | --- |
| `<F5>` | Continue / bắt đầu debug |
| `<F9>` | Bật/tắt breakpoint |
| `<F10>` | Step over |
| `<F11>` | Step into |
| `<F8>` | Step out |
| `<leader>lp` | Conditional breakpoint |
| `<leader>dr` | Mở REPL |
| `<leader>dl` | Chạy lại phiên debug trước |
| `<leader>dt` / `<F6>` | Debug test gần nhất (neotest) |

### Markdown

| Phím | Chức năng |
| --- | --- |
| `<leader>um` | Bật/tắt render Markdown |

## Format khi lưu

`none-ls` tự format khi ghi file (`BufWritePre`) nếu buffer không có lỗi chẩn đoán mức `ERROR`.
Hỗ trợ: `stylua` (Lua), `csharpier` (C#), `prettier` (web, JSON, Markdown...).

Muốn tắt tự động format, xoá/sửa phần `on_attach` trong `lua/plugins/none-ls.lua`.

## Ghi chú

- `image.nvim` cần terminal/emulator hỗ trợ Kitty graphics protocol.
- `transparent_background = true` trong catppuccin phù hợp với terminal trong suốt.
- `csharp_ls` dùng `DOTNET_ROOT=~/sdks/dotnet`; đổi đường dẫn trong `lua/plugins/lsp-config.lua` nếu SDK nằm chỗ khác.
- Cấu hình debug C# mặc định tìm file `.dll` trong `bin/Debug/` của thư mục hiện tại.
