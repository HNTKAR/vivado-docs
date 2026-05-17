# Vivado のインストール方法

## 1. Vivado のダウンロード

Xilinx の公式サイトから Vivado をダウンロードします。以下のリンクからアクセスできます。

- [AMD Vivado™ Design Suite Moving to More Flexible Licensing Options](https://www.xilinx.com/support/download/index.html)

## 2. インストーラーの実行

ダウンロードしたインストーラーを実行します。インストーラーは通常、`FPGAs_AdaptiveSoCs_Unified_SDI_2025.2_1114_2157_Lin64.bin`のような名前になっています。
まずは適当な場所に展開します。例えば、`/home/user/Downloads/vivado_installer`に展開することができます。

```bash
mkdir -p /home/user/Downloads/vivado_installer
FPGAs_AdaptiveSoCs_Unified_SDI_2025.2_1114_2157_Lin64.bin --target /home/user/Downloads/vivado_installer
```

## 3. インストールの前の準備

インストーラーを実行する前に、必要なライブラリがインストールされていることを確認してください。特に、`libncurses`と`libtinfo`のバージョンが古い場合は、シンボリックリンクを作成して互換性を確保する必要があります。以下のコマンドを実行して、必要なライブラリのシンボリックリンクを作成します。

```bash
sudo ln -s /usr/lib/x86_64-linux-gnu/libncurses.so.6 /usr/lib/x86_64-linux-gnu/libncurses.so.5
sudo ln -s /usr/lib/x86_64-linux-gnu/libtinfo.so.6 /usr/lib/x86_64-linux-gnu/libtinfo.so.5
```

## 3. インストールの実行

展開したディレクトリに移動し、インストーラーを実行します。インストーラーはコマンドラインで実行することができます。

```bash
cd /home/user/Downloads/vivado_installer
chmod +x xsetup
./xsetup -b AuthTokenGen
./xsetup -b ConfigGen
./xsetup --agree XilinxEULA,3rdPartyEULA -b Install -c /home/owner/.Xilinx/install_config.txt
```
