# サイネージ用OSイメージの作成
Raspberry Piを使ったデジタルサイネージをサクッと設置したいときがあります。

そんな時のためにOS込みのイメージを作っておけば、実機(Raspberry PiやRaspberry Pi 2)を用意してSDカードにイメージを焼くだけで、サイネージを何台でも構築することができます。

## 手順

この手順はRaspberry Piで行います。

### 1. Raspbianのインストール
SDカード(またはmicroSDカード)へRaspbianをインストールします。

次にRaspberry PiにSDカードを挿入し、Raspbian上で必要な作業を行ってください。

推奨する設定は以下のとおりです。

* raspi-configによる初期設定
* 自動ログインの設定
* スクリーンセーバおよび画面スリープの無効化 ([参照](https://github.com/mugifly/vm-signage/blob/master/README.md#how-to-disable-sleeping-of-the-hdmi-display))
* マウスカーソルの非表示化
* ログディレクトリのtmpfs化 - SDカードを長寿命化できます。

### 2. vm-signageのインストール
[README](https://github.com/mugifly/vm-signage/blob/master/README.md)に沿って、Raspbian上でvm-signageをインストールします。

### 3. パーティションの縮小
RaspbianをシャットダウンしてRaspberry PiからSDカードを取り外します。

さらにPCへSDカードを挿入してマウントし、必要最低限＋α程度のサイズにSDカード内のパーティションを縮小します。
(最小の場合は3.5GB程度にできるはずです。)

### 4. 不要なファイルの削除
PC上でSDカード内のRaspbianのルートパーティションをマウントします。

さらに不要なファイルを削除します。

* /home/pi/.bash_history
* /var/cache/ ディレクトリ下のdebconf以外のディレクトリ

### 5. イメージの作成

なるべく小さなファイルサイズにするため、まず最終セクタ番号を調べます。

    $ sudo fdisk -l /dev/mmcblk0 
    ディスク /dev/mmcblk0: 14.7 GiB, 15811477504 バイト, 30881792 セクタ
    単位: セクタ (1 * 512 = 512 バイト)
    セクタサイズ (論理 / 物理): 512 バイト / 512 バイト
    I/O サイズ (最小 / 推奨): 512 バイト / 512 バイト
    ディスクラベルのタイプ: dos
    ディスク識別子: 0x88888888
    
    デバイス       起動 開始位置 最後から セクタ サイズ Id タイプ
    /dev/mmcblk0p1          8192   122879  114688    56M  c W95 FAT32 (LBA)
    /dev/mmcblk0p2        122880  7462911 7340032   3.5G 83 Linux

この場合の最終セクタ番号は 7462911 です。

次にddコマンドでイメージを作成します。この時、countオプションとして最終セクタ番号に1を足した数を指定します。

    sudo dd if=/dev/mmcblk0 of=/home/rpi_vmsignage_xxxxxx.img count=7462912

### 参照
* http://sstea.blog.jp/raspi/backup_image.html