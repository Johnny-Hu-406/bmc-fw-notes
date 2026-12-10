# Neovim + clangd 20.1.8 安裝筆記

<!-- 圖片：把 images/ 裡的 8 張圖拖進 HackMD 上傳，再把對應的 images/xx.png 換成上傳後的網址 -->

記錄在 WSL2 Ubuntu 22.04 安裝 Neovim、clangd 20.1.8 與 LazyVim 的流程。最後用 ipmitool 的 source code 確認 clangd 可以正確跳轉到定義。

## 1. 安裝 Neovim

參考 [Neovim Install](https://neovim.io/doc/install)。LazyVim 需要安裝 Neovim 0.11 以上：

```bash
# cd /tmp
# curl -LO https://github.com/neovim/neovim/releases/latest/download/nvim-linux-x86_64.tar.gz
# sudo rm -rf /opt/nvim-linux-x86_64
# sudo tar -C /opt -xzf nvim-linux-x86_64.tar.gz
```

將 nvim 與之後放 clangd 的 `~/bin` 加入 `PATH`：

```bash
# echo 'export PATH="/opt/nvim-linux-x86_64/bin:$HOME/bin:$PATH"' >> ~/.bashrc
# source ~/.bashrc
# nvim --version | head -1
```


## 2. 安裝 clangd 20.1.8

參考 [clangd Releases](https://github.com/clangd/clangd/releases)。下載指定版本的 zip，整個資料夾放在 `~/opt`，再用 `~/bin/clangd` 連結：

```bash
# cd /tmp
# curl -LO https://github.com/clangd/clangd/releases/download/20.1.8/clangd-linux-20.1.8.zip
# unzip clangd-linux-20.1.8.zip -d ~/opt
# mkdir -p ~/bin
# ln -sf ~/opt/clangd_20.1.8/bin/clangd ~/bin/clangd
```

確認版本：

```bash
# clangd --version
clangd version 20.1.8

# which clangd
/home/<user>/bin/clangd
```


## 3. 安裝 LazyVim
LazyVim 是一個由 lazy.nvim 驅動的 Neovim 設定，讓使用者依需要調整設定與安裝擴充外掛，可以把 Neovim 變成更完整客製化的 IDE。

參考 [LazyVim Installation](https://www.lazyvim.org/installation) 進行安裝：

```bash
# mv ~/.config/nvim ~/.config/nvim.bak 2>/dev/null
# git clone https://github.com/LazyVim/starter ~/.config/nvim
# rm -rf ~/.config/nvim/.git
# nvim
```

第一次執行 `nvim` 會自動安裝外掛，全部顯示 `already up to date` 後按 `q` 關閉，再輸入 `:q` 離開。

![01-lazyvim-first-launch](https://hackmd.io/_uploads/HkH2JGDeXx.png)



## 4. 設定 lsp.lua

LazyVim 預設用 Mason 另外下載 clangd。改成使用 `~/bin/clangd`：

```bash
# mkdir -p ~/.config/nvim/lua/plugins
# cat > ~/.config/nvim/lua/plugins/lsp.lua << 'EOF'
local home = os.getenv("HOME")

return {
  {
    "neovim/nvim-lspconfig",
    opts = {
      servers = {
        clangd = {
          mason = false,
          cmd = {
            home .. "/bin/clangd",
            "--background-index",
            "--clang-tidy",
            "--header-insertion=iwyu",
            "--completion-style=detailed",
            "--function-arg-placeholders",
            "--fallback-style=llvm",
            "--query-driver=" .. home .. "/openbmc/build/romulus/tmp/sysroots-components/x86_64/gcc-cross-arm/usr/bin/arm-openbmc-linux-gnueabi/*",
          },
        },
      },
    },
  },
}
EOF
```

參數意義：

- `mason = false`：不讓 Mason 另外安裝 clangd。
- `home .. "/bin/clangd"`：指定 clangd 路徑，`..` 是 Lua 的字串串接。
- `--background-index`：背景建立整個專案的索引，`gr` 才找得到其他檔案的引用。
- `--clang-tidy`：顯示 clang-tidy 靜態檢查警告。
- `--header-insertion=iwyu`：補全時自動加入需要的 `#include`。
- `--completion-style=detailed`：補全清單分開列出每個多載。
- `--function-arg-placeholders`：補全函式時填入參數佔位符。
- `--fallback-style=llvm`：專案沒有 `.clang-format` 時用 LLVM 風格。
- `--query-driver=...`：允許 clangd 執行的交叉編譯器路徑 (白名單)。目前練習 ipmitool 是使用系統 gcc 編譯，暫時還不用更改。

## 5. 啟用 lang.clangd

在 nvim 輸入 `:LazyExtras` 後，輸入 `/lang.clangd` 後按 `Enter`，游標跳到該行。 按 `x` 啟用，該行移到 Enabled Languages。 最後按 `q` 關閉，`:q` 離開後重開 nvim。

![image](https://hackmd.io/_uploads/HyvZ5ZPeXx.png)

重開後會自動安裝 `clangd_extensions.nvim`，按 `q` 關閉 Lazy 視窗，再次重新啟動後出現以下畫面：

![04-clangd-extensions-installed](https://hackmd.io/_uploads/B12TkMweQx.png)



背景第 2 行灰色的 `format:` 是 clangd 的 inlay hint (參數名稱提示)，看得到代表 clangd 已啟動。

## 6. 用 hello.c 驗證 clangd 安裝成功

```bash
# mkdir -p ~/test && cd ~/test
# printf '#include <stdio.h>\nint main(void) {\n    printf("hi\\n");\n    return 0;\n}\n' > hello.c
# nvim hello.c
```

| 檢查 | 操作 | 預期結果 |
| --- | --- | --- |
| clangd 狀態 | `:checkhealth vim.lsp` | clangd 為 active client，路徑 `~/bin/clangd` |
| 顯示說明 | 游標在 `printf` 按 `Shift` + `k` | 跳出 `printf` 宣告 |
| 跳到定義 | 游標在 `printf` 依序按 `g`、`d` | 開啟 `/usr/include/stdio.h` |
| 跳回原處 | `Ctrl-o` | 回到 `hello.c` |

## 7. 編譯 ipmitool 並產生 compile_commands.json

clangd 從 `compile_commands.json` 得知每個 `.c` 的編譯參數。 使用 bear 紀錄編譯 ipmitool 作為練習產生 `compile_commands.json`：

```bash
# sudo apt install -y autoconf automake libtool pkg-config libssl-dev libreadline-dev bear
# cd ~
# git clone https://codeberg.org/IPMITool/ipmitool.git
# cd ~/ipmitool
# ./bootstrap
# ./configure
# bear -- make -j8
# ls -lh compile_commands.json
# ./src/ipmitool -V
```

如果編譯還沒完成就先執行 `nvim src/ipmitool.c` ，會因為 `compile_commands.json` 不存在導致開啟時出現錯誤紅字提示，這邊觀察到`#include <config.h>` 變暗色表示 clangd 沒讀到編譯參數。

![05-ipmitool-no-compile-commands](https://hackmd.io/_uploads/Bke1lGwg7e.png)

## 8. 在 ipmitool 練習跳轉

我用 `src/ipmitool.c ipmi_fru_main[L98]` 作為練習，一層一層透過 `g`、`d` 往下追蹤定義，從 `fru` 指令追到 `send()`：

```
ipmitool_cmd_list[] ("fru")
 → ipmi_fru_main
 → ipmi_fru_print_all
 → rsp = intf->sendrecv(intf, &req)          函式指標
```

使用空白鍵、`s`、`g` 開啟搜尋，輸入 `.sendrecv=` 查詢賦值的位置:

![image](https://hackmd.io/_uploads/r1tKA-wgmx.png)

繼續往下追:
```
 → ipmi_lanplus_send_ipmi_cmd                // src/plugins/lanplus/lanplus.c
     → ipmi_lanplus_send_payload
        →ipmi_lanplus_build_v2x_ipmi_cmd
            → ipmi_lanplus_build_v2x_msg
                → ipmi_lan_send_packet
                    → send(intf->fd, data, data_len, 0)
```

完成 clangd 跳轉的練習，追 code 非常方便。