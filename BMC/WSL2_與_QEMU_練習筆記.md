# OpenBMC WSL2 與 QEMU 練習筆記

記錄在 Windows PC 使用 WSL2、Ubuntu、QEMU 與 OpenBMC firmware 進行 BMC 模擬練習的流程。 最後使用 ipmitool 進行簡易的測試。

## 1. 使用 WSL2 與安裝 Ubuntu

參考 [How to install Linux on Windows with WSL。](https://learn.microsoft.com/en-us/windows/wsl/install)

以系統管理員身分開啟 Windows PowerShell，查看目前可以安裝的 Linux 發行版 (distro)：

```powershell
# wsl --list --online

NAME                            FRIENDLY NAME
Ubuntu                          Ubuntu
Ubuntu-26.04                    Ubuntu 26.04 LTS
Ubuntu-24.04                    Ubuntu 24.04 LTS
Ubuntu-22.04                    Ubuntu 22.04 LTS
openSUSE-Tumbleweed             openSUSE Tumbleweed
openSUSE-Leap-16.1              openSUSE Leap 16.1
...
```

安裝 Ubuntu-22.04，第一次啟動時需設定 Linux 使用者名稱與密碼：

```powershell
# wsl.exe --install -d Ubuntu-22.04
# wsl
```

列出已安裝的發行版、狀態及 WSL 版本：

```powershell
# wsl.exe --list --verbose

  NAME            STATE           VERSION
* Ubuntu-22.04    Running         2
```

Note : 可以同時開啟多個 WSL 終端。例如第一個終端執行 QEMU，第二個終端執行 `ipmitool`。

## 2. 安裝 QEMU

進入 WSL 後執行：

```bash
# sudo apt update
# sudo apt install qemu-system-arm qemu-utils
```

確認 QEMU：

```bash
# qemu-system-arm --version

QEMU emulator version 6.2.0 (Debian 1:6.2+dfsg-2ubuntu6.31)
Copyright (c) 2003-2021 Fabrice Bellard and the QEMU Project developers
```

確認支援的 ASPEED 平台：

```bash
# qemu-system-arm -machine help | grep -E 'ast2500|ast2600|romulus'

ast2500-evb          Aspeed AST2500 EVB (ARM1176)
ast2600-evb          Aspeed AST2600 EVB (Cortex-A7)
romulus-bmc          OpenPOWER Romulus BMC (ARM1176)
```

`qemu-system-arm` 是 ARM 系統模擬器；`-machine help` 列出虛擬硬體平台；`grep` 只保留指定平台名稱。

## 3. 編譯前準備

調高 WSL 可用記憶體，例如提高到 24 GB。在 Windows PowerShell 執行，重新開啟 WSL 後才會生效：

```powershell
# Set-Content -Path "$env:USERPROFILE\.wslconfig" -Value "[wsl2]`nmemory=24GB`nswap=16GB"
# Get-Content "$env:USERPROFILE\.wslconfig"
# wsl --shutdown
# wsl
```

進入 WSL 後確認修改結果：

```bash
# free -h
```

## 4. 安裝與編譯 OpenBMC romulus

安裝 Yocto 官方要求的 Ubuntu 套件，並設定 BitBake 需要的 `en_US.UTF-8` 語系：

```bash
# sudo apt update
# sudo apt install -y build-essential chrpath cpio debianutils diffstat file gawk gcc git \
  iputils-ping libacl1 liblz4-tool locales python3 python3-git python3-jinja2 \
  python3-pexpect python3-pip python3-subunit socat texinfo unzip wget xz-utils zstd tmux
# sudo locale-gen en_US.UTF-8
# sudo update-locale LANG=en_US.UTF-8
# source /etc/default/locale
```

取得 source code，建議放在 Linux home directory，不要放在 `/mnt/c` 下編譯，以減少檔案存取效能問題：

```bash
# cd ~
# git clone https://github.com/openbmc/openbmc
# cd ~/openbmc
```

把目前的 shell 設定成 romulus 的 Yocto 建置環境：

- OpenBMC source code 裡每塊板子都有自己的設定資料夾，romulus 的在 `meta-ibm/meta-romulus/`，執行 `. setup romulus`:
    - 建立 `build/romulus/`，將編譯過程的所有檔案都放在這裡，並自動切換到此目錄。
    - 將 `bitbake`、`devtool` 等常用指令加入 `PATH`。
    - 設定只存在於當下的終端機視窗。每次開新視窗或重開機後，要用 `bitbake` 或 `devtool` 前都要重新執行。

```bash
# . setup romulus
# echo $BUILDDIR
```

執行後檢查 `echo $BUILDDIR` 會顯示建置目錄路徑，例如 `/home/<user>/openbmc/build/romulus`，有顯示代表環境設定成功。

開始編譯 romulus：

```bash
# bitbake obmc-phosphor-image
```

## 5. 啟動 Romulus BMC QEMU

編譯完成後用這份韌體開機：

```bash
qemu-system-arm -m 256 -M romulus-bmc -nographic \
  -drive file=$HOME/openbmc/build/romulus/tmp/deploy/images/romulus/obmc-phosphor-image-romulus.static.mtd,format=raw,if=mtd \
  -net nic -net user,hostfwd=:127.0.0.1:2222-:22,hostfwd=:127.0.0.1:2443-:443,hostfwd=udp:127.0.0.1:2623-:623,hostname=qemu
```

參數意義：

- `-m 256`：分配 256 MB 記憶體給 BMC。
- `-M romulus-bmc`：模擬 Romulus BMC 平台。
- `-nographic`：將 serial console 顯示在目前終端。
- `format=raw`：明確指定 firmware 是 raw image，避免格式探測警告。
- `if=mtd`：將 image 掛載成 BMC flash。
- `-net nic`：建立虛擬網卡。
- `-net user`：使用 user mode 網路，搭配 `hostfwd` 轉送 port。
- `hostfwd=tcp:127.0.0.1:2222-:22`：把主機 TCP 2222 轉送到 BMC 的 SSH (22)。
- `hostfwd=tcp:127.0.0.1:2443-:443`：把主機 TCP 2443 轉送到 BMC 的 HTTPS / Redfish (443)。
- `hostfwd=udp:127.0.0.1:2623-:623`：把主機 UDP 2623 轉送到 BMC 的 IPMI (623)。IPMI 使用 UDP，一定要寫 `udp`；省略協定時預設為 `tcp`。
- `hostname=qemu`：設定 BMC 透過 DHCP 取得的主機名稱。

等待 OpenBMC 完整開機並登入，預設帳號為：

```text
帳號：root
密碼：0penBmc
```

離開 QEMU 可按 `Ctrl+A`，放開後按 `X`。

Note : 也可以建立腳本，方便之後使用
```
mkdir -p ~/bin
cat > ~/bin/bmc-qemu << 'EOF'
#!/bin/bash
qemu-system-arm -m 256 -M romulus-bmc -nographic \
  -drive file=$HOME/openbmc/build/romulus/tmp/deploy/images/romulus/obmc-phosphor-image-romulus.static.mtd,format=raw,if=mtd \
  -net nic -net user,hostfwd=:127.0.0.1:2222-:22,hostfwd=:127.0.0.1:2443-:443,hostfwd=udp:127.0.0.1:2623-:623,hostname=qemu
EOF
chmod +x ~/bin/bmc-qemu
```

## 6. 使用 ipmitool

在第二個 WSL 終端安裝：

```bash
# sudo apt update
# sudo apt install ipmitool
```

在第二個 WSL 終端使用：

```bash
# ipmitool -I lanplus \
  -H 127.0.0.1 \
  -p 2623 \
  -U root \
  -P 0penBmc \
  -C 17 \
  mc info

Device ID                 : 0
Device Revision           : 0
Firmware Revision         : 3.01
IPMI Version              : 2.0
Manufacturer ID           : 0
Manufacturer Name         : Unknown
Product ID                : 0 (0x0000)
Product Name              : Unknown (0x0)
Device Available          : yes
Provides Device SDRs      : yes
Additional Device Support :
    Sensor Device
    SEL Device
    FRU Inventory Device
    Chassis Device
Aux Firmware Rev Info     :
    0x00
    0x00
    0x00
    0x00
```

`-I lanplus` 使用 IPMI 2.0 RMCP+；`-p 2623` 對應 QEMU 轉送的 UDP port；`-C 17` 指定與此 OpenBMC image 相容的 cipher suite，沒有指定時可能出現 `invalid authentication algorithm`。