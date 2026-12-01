# MS-S1 MAX & Halogen のサーバ機と、Cline<br>クライアント機の構築

本稿はローカル LLM でコード生成を行うための、ハードウェア＆ソフトウェアの設定について記したものである。

## 1. ハードウェア/ソフトウェア構成

### 1-1. ハードウェア

まず PC は、**MS-S1 MAX (Strix Halo 128GB)** も含めて 2台 用意する。具体的には以下の通り。

| AI サーバ / クライアント | PC |
| --- | --- |
| AI サーバ | MS-S1 MAX |
| クライアント | 開発・テスト実行用 Windows11 機 |

また MS-S1 MAX には、新規に SSD (2TB) を用意する。そして OS のインストール後は、以下のような構成になる。ただし AI サーバ としては、スロット2 の Windows は使わない。

| スロット | 既存/新規 SSD | インストール OS |
| --- | --- | --- |
| 1 | 新規 SSD (2TB) | Ubuntu 26.04.1 LTS (desktop) |
| 2 | 既存 SSD (2TB) | プリインストール Windows11 Pro |

#### 1-1-1. 用意するハードウェア一覧

上記より、以下のようなハードウェアが必要となる。

- MS-S1 MAX (Strix Halo 128GB)
- 開発・テスト実行用 Windows11 機
- MS-S1 MAX 用 SSD (2TB)。読み書き速度が速いもの
- Ubuntu インストール用 USB メモリ (8GB 以上、USB 3.2 Gen 1 以上が良い)

その他、各 PC 用のディスプレイ/キーボード/マウス/ケーブル類 等も必要。

### 1-2. 主要ソフトウェア (OS 以外)

最終的に、**AI サーバ機 (Ubuntu SSD)** と **クライアント機** には、下記のようなソフトウェアをインストールすることになる。
(その他、それに付随したソフトウェアのインストールも必要)

| AI サーバ / クライアント | 主要ソフトウェア |
| --- | --- |
| AI サーバ (Ubuntu SSD) | Halogen Qwen3.8-Flash-Next (モデル)<br>halogen-flash-server (エンジン)<br>openssh-server (SSH サーバ) |
| クライアント | Visual Studio Code (コード エディター)<br>Cline (コーディングエージェント) |

また AI サーバ と クライアント に対し、下記ソフトウェアのインストールも行う。

| ソフトウェア | 説明 |
| --- | --- |
| Chrome | その場で検索 (もしくは AI モード実行を) したり、GUI で行うソフトウェア・ダウンロードのため。 |
| Cherry Studio | AI チャットツール。ローカル LLM の動作確認のために使用した。 |

## 2. 初期設定 (Windows11 Pro) --- 最初の電源起動時

### 2-1. 最初の電源起動時

- 初期設定段階 (最初の電源起動時) には、ネットワークを接続しないこと。

### 2-2. BIOS 側で専用 VRAM(UMA) を最小限(2GB)に設定

1. PC 起動時に Delete キーを連打して BIOS 画面に入る。
2. "Advanced" > "AMD CBS" > "NBIO Common Options" > "GFX Configuration" を開く。
3. "UMA Frame Buffer Size" を選択し、2GB に設定する。(選択できる最小値は 1GB になっていた)
   - "Auto" や "64GB"/"96GB" にはしないこと。
4. "Save&Exit" > "Save Changes and Exit" で、保存＆再起動を行う。

### 2-3. Windows11 Pro の初期設定

- (私の MS-S1-MAX では) 初期設定の時には、英語キーボードの状態から変わらなかった。
   - "セキュリティの質問" 時に、答えをカナや漢字で入れる方法が分からなかったので、日本語で記述できない。
      - とりあえずココでは適当な答えを英字で入れておいた。

### 2-4. 初期設定後の操作

#### 2-4-1. ネットワークを接続

- LAN ケーブルを繋ぐ。

#### 2-4-2. キーボードの設定

1. "スタート" > "設定" > "時刻と言語" > "言語と地域" の順にクリック。
2. "日本語" > "言語のオプション" > "キーボードレイアウト" の順にクリック。
3. "レイアウトを変更する" で、"日本語キーボード(106/109 キー)" を選択。
4. "今すぐ再起動する" をクリック。

#### 2-4-3. セキュリティの質問 の変更

※ 初期設定の時にマトモな答えを入力できなかったので、ココで変更。

1. "ファイル名を指定して実行" を開く。
2. コマンド ```ms-cxh://setsqsalocalonly``` を入力して "OK" をクリック。
3. 画面の指示に従って、現在のパスワードを入力する。
4. 3つの質問と答えを新たに選択・入力して "完了" をクリック。

#### 2-4-4. BitLocker を OFF にする

※ Windows11 Pro (24H2 以降) はデフォルトで、BitLocker が ON になっている。この場合、後で<br>
　 "Windows インストールの SSD" を 1番スロットから2番に移した時 (デュアルブート時)、Windows<br>
　 を起動すると回復キーを聞いてきて面倒なので、OFF にしておく。

1. "スタート" > "設定" > "プライバシーとセキュリティ" > "デバイスの暗号化" の順にクリック。
2. "デバイスの暗号化" を OFF にする。(しばらく待たされる)

#### 2-4-5. 高速スタートアップの無効化

※ デュアルブートの設定時、これを行わないとうまくいかない場合がある。

1. "コントロール パネル" > ("ハードウェアとサウンド") > "電源オプション" ><br>"電源ボタンの動作を選択する"をクリック。
2. "現在利用可能ではない設定を変更します" をクリック。
3. "高速スタートアップを有効にする(推奨)" のチェックを外す。
4. "変更の保存" ボタンをクリック。

## 3. アップデート (Windows11 Pro)

### 3-1. Windows Update

- 新たなアップデートが無くなるまで、Windows Update を繰り返す。

### 3-2. ドライバー等のアップデート

#### 3-2-1. Minisforum 製品サポートのページを開く

- 下記のページを開く。<br>
  <https://www.minisforum.com/ja/pages/product-info>

#### 3-2-2.ドライバーパッケージ のダウンロード＆実行

- MS-S1 MAX の "ドライバーとダウンロード" から下記をダウンロード＆実行。
   - "ドライバーパッケージ"

#### 3-2-3. チップセット＆グラフィックスドライバー のダウンロード＆実行

1. MS-S1 MAX の "ドライバーとダウンロード" から下記を選択。
   - "チップセット＆グラフィックスドライバー"
1. AMD の "Drivers and Support for Processors and Graphics" のページが開く。
2. "Windows 10/11 Drivers" の "Download Windows Drivers" をクリック。
3. ダウンロードしたインストーラを実行する。

### 3-3. 26H2 へのアップデート

※ 私の MS-S1 MAX では、初期設定したばかりの Windowes11 は 24H2 となっていた。2026年11月<br>
　 現在、最新の Windowes11 は 26H2 のはず。

#### 3-3-1. インストールアシスタントのダウンロード＆実行

1. 下記の "Windows 11 インストールアシスタント" ページを開く。<br>
   <https://www.microsoft.com/ja-jp/software-download/windows11>

2. "Windows 11 インストール アシスタント" の "今すぐダウンロード" をクリック。
3. ダウンロードしたファイルを実行する。

#### 3-3-2. 25H2 へのアップデート

※ (私の MS-S1-MAX では) 一気には 26H2 に出来なかったので、まずは 25H2 にする。

1. 下記のページを開くと、下記のダウンロードが走る。KB5054156 x64 (Intel、AMD CPU用)<br>
   <https://catalog.sf.dl.delivery.mp.microsoft.com/filestreamingservice/files/fa84cc49-18b2-4c26-b389-90c96e6ae0d2/public/windows11.0-kb5054156-x64_a0c1638cbcf4cf33dbe9a5bef69db374b4786974.msu>
2. ダウンロードしたファイルを実行する。
3. 再起動後、"スタート" > "設定" > "システム" > "バージョン情報" を開く。
4. "Windows の情報" の "バージョン" の値が、25H2 になっていれば OK。
5. 再度、新たなアップデートが無くなるまで、Windows Update を繰り返す。

#### 3-3-3. 26H2 へのアップデート

1. 下記のページを開くと、下記のダウンロードが走る。KB5121794 x64 (Intel、AMD CPU用)<br>
   <https://catalog.sf.dl.delivery.mp.microsoft.com/filestreamingservice/files/94520a88-858f-4832-a57d-7211f6d84a4e/public/Windows11.0-KB5121794-x64_5e20a3cce48d6611b16bdec42b07167f5456586a.msu>
2. ダウンロードしたファイルを実行する。
3. 再起動後、"スタート" > "設定" > "システム" > "バージョン情報" を開く。
4. "Windows の情報" の "バージョン" の値が、26H2 になっていれば OK。
5. 再度、新たなアップデートが無くなるまで、Windows Update を繰り返す。

## 4. Ubuntu 26.04.1 LTS インストーラの作成<br>　(Windows 上)

1. 8GB 以上の USB メモリを用意する。USB 3.2 Gen 1 等、なるべく高速のものが良い。<br>(※中身のデータはすべて消去される)
2. 下記から ISO ファイル (Desktop image) をダウンロード。<br>
   <https://releases.ubuntu.com/26.04.1/ubuntu-26.04.1-desktop-amd64.iso>
3. Rufus (標準)を下記からダウンロードする。<br>
   <https://rufus.ie/ja/#download>
4. USB メモリを、USB 3 以上のポートに接続する。
5. rufus-X.XX.exe をダブルクリックで起動。
6. "デバイス" 欄で、先ほど挿した USB メモリが選択されていることを確認。
7. "ブートの種類" の右側にある "選択" ボタンを押し、事前にダウンロードしておいた<br>Ubuntu 26.04.1 の ISO ファイルを選ぶ。
8. その他の設定は、通常 変更しなくて良い。
9. "スタート" ボタンをクリック。
10. ステータスバーが "準備完了 (READY)" になり、緑色がいっぱいになったら作成完了。<br>Rufus を閉じて USB メモリを安全に取り外す。

## 5. Ubuntu 用 "M2 NVMe SSD" への交換

1. 下記のページを開く。<br>
   <https://www.minisforum.com/ja/pages/product-info>
2. MS-S1 MAX の "ユーザーマニュアル" をダウンロード＆実行。
3. ダウンロードファイルの中から日本語マニュアルを開く。
4. SSD 交換の項目があるので、元の SSD (Windows インストールの SSD) を外し、空の SSD<br>(Ubuntu インストール用) を取り付ける。

## 6. Ubuntu のインストール

### 6-1. BIOS の設定

#### 6-1-1. BIOS に入る

1. PC 起動時に Delete キーを連打して BIOS 画面に入る。

#### 6-1-2. 起動設定

2. "Boot" を選択。
3. "Boot Option #1" を USB メモリ にする。

#### 6-1-3. セキュアブートの無効化

※ デュアルブートの設定時、これを行わないとうまくいかない場合がある。

4. "Security" を選択。
5. "Secure Boot" を Disabled にする。

#### 6-1-4. 終了

6. "Save&Exit" > "Save Changes and Exit" で、保存＆再起動を行う。

### 6-2. インストール

- USBから起動すると、"Try Ubuntu" "Install Ubuntu" の選択画面が出るので、"Install Ubuntu" を選ぶ。
- 言語選択では、日本語 を選ぶ。
- キーボードレイアウトの画面で、日本語キーボードを使っているなら "Japanese" > "Japanese" を選ぶ。
- 設定終了時での再起動後、以下のメッセージが出たら USB メモリを抜いて、Enter キーを押す。
  ```
  Please remove the installation medium, then press ENTER
  ```

## 7. Windows 用 "M2 NVMe SSD" の再装着と後処理

### 7-1. 再装着

- 先程外した元の SSD (Windows インストール済みの SSD) を、2番目の M.2 スロット に装着する。<br>
2番目のスロットは 1番目より動作速度が遅いので注意。

### 7-2. 後処理

(参考) <https://zenn.dev/deyama_wfh/articles/671f10475c3cf0>

#### 7-2-1. BIOS の起動順位の設定

1. PC 起動時に Delete キーを連打して BIOS 画面に入る。
2. Boot を選択。
3. Boot Option #1 を "Ubuntu の入ったSSD" (あるいはGRUB/shim) にする。
4. "Save&Exit" > "Save Changes and Exit" で、保存＆再起動を行う。

#### 7-2-2. Ubuntu 側で GRUB を更新して Windows 11 を検出

1. ターミナルで以下のコマンドを実行し、OSプロローグ (os-prober) が有効になっているか確認・<br>更新。
   ```
   sudo update-grub
   ```

2. 出力に Windows Boot Manager が表示されない場合 (os-prober が無効になっている場合) は、<br>
以下を実行。

   - 2-1. /etc/default/grub をエディターで開く。
     ```
     sudo nano /etc/default/grub
     ```

   - 2-2. 以下の行を追加またはコメントアウト (#) を解除し、保存する。
     ```
     GRUB_DISABLE_OS_PROBER=false
     ```

   - 2-3. ターミナルで以下のコマンドを実行する。出力に Windows Boot Manager が表示が<br>
     出ていれば成功。
     ```
     sudo update-grub
     ```

1. 再起動すると、GRUB のメニュー画面に Ubuntu と Windows 11 の両方が表示されるようになる。
2. GRUB 上で Ubuntu を選択して (もしくは一定時間放置して)、Ubuntu が起動することを確認。
3. Ubuntu 上で再起動。
4. GRUB 上で Windows 11 を選択して、Windows が起動することを確認。
5. Windows 上で再起動。

<br>

**次に進みましょう。**

> (NOTE) 以降、(この PC では) Ubuntu 上での作業とする。(本 PC 上の Windows は放置。。。)

<br>

## 8. (オマケ) Chrome のインストールおよび<br>　AI モードの有効化

私は Chrome 上で Google AI モード を使うことが多いので、Ubuntu でも同じようにしたい。<br>そのため以下の操作を行う。

### 8-1. Chrome のインストール

1. Ubuntu (デスクトップ) に標準で付いている Firefox を起動。
2. chrome と検索して、"Chrome をダウンロード" のページを開く。
3. "Chrome をダウンロード" をクリック。
4. "64 bit .deb (Debian/Ubuntu用)" を選択し、ファイルを保存。
5. 保存したファイル (.deb) をダブルクリックし、"App Center" から "インストール" をクリック。

### 8-2. AI モードの有効化

このままでは (日本では？) Chrome のアドレス欄に "AI モード" が出てこないので、下記のようにする。

1. ~/.bashrc をエディターで開く。
   ```
   sudo nano ~/.bashrc
   ```

2. 末尾に以下の行を追加し、保存する。
   ```
   alias chrome='google-chrome-stable --enable-features=Glic,GlicSidePanel,GlicActor --varistions-override-country=us'
   ```

3. 再起動後、Ubuntu 上の Chrome のアドレス欄に "AI モード" が表示されることを確認。

## 9. Halogen Qwen3.8-Flash-Next と halogen-flash-server<br>　の作業

### 9-1. 事前作業

#### 9-1-1. GPU デバイス (/dev/kfd と /dev/dri) へのアクセス権付与

1. rootless Podman (一般ユーザー権限でのコンテナ実行) で Strix Halo の GPU を使うため、ログイン<br>
ユーザーを video と render グループに追加する。具体的には以下のコマンドを実行すればよい。
   ```
   sudo usermod -aG video,render $USER
   ```

1. 再起動を行う。

#### 9-1-2. pipx を使った Hugging Face CLI の導入

- Ubuntu 26.04 では pip install を直接叩くと externally-managed-environment エラーが発生する。<br>
システムパッケージの pipx を使って隔離環境にインストールすること。
  ```
  sudo apt update && sudo apt install -y podman pipx
  pipx ensurepath
  pipx install "huggingface_hub[cli,hf_xet]"
  ```

#### 9-1-3. その他のパッケージをインストール

1. 以下のパッケージをインストール。
   ```
   sudo apt install python3-huggingface-hub
   ```

2. python 関連をのパッケージをインストール。
   ```
   sudo apt update
   sudo apt install -y python3 python3-pip python3-venv
   ```

3. curl のインストール。
   ```
   sudo apt update
   sudo apt install -y curl
   ```

4. uv のインストール。
   ```
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

   ```uv -V``` でエラーが発生する場合は、下記を実行。
   ```
   export PATH="$HOME/.local/bin:$PATH"
   ```

### 9-2. Halogen Qwen3.8-Flash-Next のダウンロード

- 以下のように、Halogen Qwen3.8-Flash-Next をダウンロードする。
  ```
  # 1. モデル保存先ディレクトリの作成
  mkdir -p ~/data/halogen-models
  
  # 2. Halogen 専用最適化済みモデル (約 308GB) のダウンロード (私の環境で 45分ぐらい)
  hf download peonist-ai/halogen-qwen3.8-flash-next --local-dir ~/data/halogen-models
  ```

### 9-3. halogen-flash-server 関連の設定

#### 9-3-1. リポジトリのクローンとディレクトリ移動

1. halogen-flash-server を git クローンする。
   ```
   mkdir -p ~/work
   cd ~/work
   git clone https://github.com/peonist-ai/halogen-flash-server.git
   ```

#### 9-3-2. ホストの video と render のグループID (GID) を確認

1. video と render のグループID (GID) を確認するため、下記のコマンドを実行。
   ```
   getent group video render
   ```

2. 出力文字列各行の 3列目が必要となるので、例えば出力が以下の場合は 44 と 990 をメモっておく。
   ```
   video:x:44:xxxxx
   render:x:990:xxxxx
   ```

#### 9-3-3. Docker用の設定ファイルを作成

1. docker-compose.override.yml (新規ファイル) をエディターで開く。
   ```
   cd ~/work/halogen-flash-server
   nano docker-compose.override.yml
   ```

2. docker-compose.override.yml に下記を記述し、保存する。(44 と 990 の部分は 9-3-2. で確認した数字に変える)
   ```
   services:
     engine:
       group_add: !override ["44", "990"]
   ```

#### 9-3-4. モデルパスの指定 (.env ファイルの作成)

- 毎回コマンドで HALOGEN_MODELS=/home/<ユーザー名>/data/halogen-models と打つ手間を省くため、.env ファイル
(新規ファイル) にモデルの保存場所を書き込んでおく。
  ```
  cd ~/work/halogen-flash-server
  echo "HALOGEN_MODELS=/home/<ユーザー名>/data/halogen-models" > .env
  ```

### 9-4. Docker 関連の設定

(参考)<br>
<https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository> <br>
<https://tukumolog.com/ubuntu-docker-compose-install-2026/>

1. 古い Docker 環境の削除
   ```
   for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done
   ```

2. GPG キーとリポジトリを登録
   ```
   sudo apt-get update
   sudo apt-get install ca-certificates curl gnupg
   
   # Docker 公式の GPG キーを追加
   sudo install -m 0755 -d /etc/apt/keyrings
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
   sudo chmod a+r /etc/apt/keyrings/docker.gpg
   
   # リポジトリをAPTソースリストに追加
   echo \
     "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
     $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
     sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   
   sudo apt-get update
   ```

3. Docker Engine と Docker Compose のインストール
   ```
   sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
   ```

4. 一般ユーザーでの実行設定 (Post-installation)

   - デフォルトでは sudo を付けないと実行できないため、現在のユーザーを docker グループに追加する。
     ```
     sudo usermod -aG docker $USER
     ```

5. 再起動を行う。

6. 動作確認
   ```
   docker compose version
   ```

## 10. halogen-flash-server の起動と確認

### 10-1. 起動

- halogen-flash-server を起動する。
  ```
  cd ~/work/halogen-flash-server
  docker compose up -d
  ```

### 10-2. 動作確認

1. ヘルスチェックの確認
   ```
   curl -s http://localhost:8731/health | python3 -m json.tool
   ```

2. モデル一覧の取得確認 (OpenAI 互換 API)
   ```
   curl -s http://localhost:8731/v1/models | python3 -m json.tool
   ```

3. 簡単な推論テスト (チャット補完)
   ```
   curl http://localhost:8731/v1/chat/completions \
     -H "Content-Type: application/json" \
     -d '{
       "model": "Qwen3.8-Flash-Next",
       "messages": [{"role": "user", "content": "Hello!"}]
     }' | python3 -m json.tool
   ```

### 10-3. サーバーの停止＆再起動

1. 停止
   ```
   cd ~/work/halogen-flash-server
   docker compose down
   ```

2. 再起動
   ```
   cd ~/work/halogen-flash-server
   docker compose restart
   ```

### 10-4. サーバーの 起動用 GUI と 停止用 GUI のアイコン 作成

起動用 GUI と 停止用 GUI のアイコンは、デスクトップに有るものとする。

#### 10-4-1. 起動用 GUI アイコン

1. デスクトップ (ファイルマネージャー) に start_halogen.desktop という名のファイルを作り、内容を以下のようにする。
   ```
   [Desktop Entry]
   Type=Application
   Name=start_halogen
   Exec=gnome-terminal -- bash -c "cd ~/work/halogen-flash-server; docker compose up -d; exec bash"
   Icon=utilities-terminal
   Terminal=true
   ```

2. start_halogen.desktop を "右クリック" > "プロパティ" で、"プログラムとして実行可能" を ON にする。
3. デスクトップ (画面) 上の start_halogen アイコンを右クリック して、"起動を許可する" を選択。

#### 10-4-2. 停止用  GUI アイコン

1. デスクトップ (ファイルマネージャー) に stop_halogen.desktop という名のファイルを作り、内容を以下のようにする。
   ```
   [Desktop Entry]
   Type=Application
   Name=stop_halogen
   Exec=gnome-terminal -- bash -c "cd ~/work/halogen-flash-server; docker compose down; exec bash"
   Icon=utilities-terminal
   Terminal=true
   ```

2. stop_halogen.desktop を "右クリック" > "プロパティ" で、"プログラムとして実行可能" を ON にする。
3. デスクトップ (画面) 上の stop_halogen アイコンを右クリック して、"起動を許可する" を選択。

### 10-5. ベンチマーク

※ ベンチマークを行う場合は、サーバーを停止しておく。(10-3. の 1. や、10-4-2. を参照)

#### 10-5-1. ベンチマーク(prefill & decode)
```
cd ~/work/halogen-flash-server
docker compose run --rm engine sweep -p 8192,32768 -n 128 -r 3
```

私の環境では、以下の結果となった。(pp: prefill、tg: decode)

| type | tokens | toks/s |
| --- | --- | --- |
| pp8192 | 8181 | 2062.79 ± 7.57 |
| pp32768 | 32767 | 2001.26 ± 18.47 |
| tg128 | 128 | 72.06 ± 11.30 |

#### 10-5-2. ベンチマーク(decode)
```
cd ~/work/halogen-flash-server
docker compose run --rm engine bench mtp 256 low 1
```

同じく私の環境では、以下の結果となった。

|  | mean | min | max |
| --- | --- | --- | --- |
| toks/s | 69.90 | 55.47 | 84.81 |

## 11. チャットによる動作確認 (Ubuntu 上)

ここでは、Cherry Studio を使う。(halogen-flash-server は起動しておくこと。10-1. や 10-4-1. を参照)

1. 下記のページを開く。<br>
   <https://cherryai.com/download>
2. "Linux・x64" > "Dev Version" 上で、ダウンロードボタンをクリック。
3. ダウンロードしたファイルを開いて、アプリセンター上で "インストール" をクリック。
4. Cherry Studio を最初に起動したときは、"Connect CherryIN" と "Set up another provider" のどちらかを選ぶ必要があるので、
"Set up another provider" を選択。
5. "設定" ボタンをクリック。
6. モデルプロバイダー から "OpenAI" を選択し、下記を入力。
    - API キー： 任意の文字列 (例： dummy)
    - API ホスト： http://localhost:8731/v1
7. "Models" > "Sync models" 右の "+" ボタンをクリックし、下記を入力。
    - Model ID： halogen
    - Model Name： Halogen Qwen3.8 Flash Next
    - Group Name： halogen
8. 画面右上のトグルボタンを ON にして、"Next" ボタンをクリック。
9. 次の画面で全て "Halogen Qwen3.8 Flash Next" を選んで、"Get Started" ボタンを押す。
10.  左下の "Setting" ボタンをクリックし、"General" > "Interface language" を "日本語" にする。
11. "戻る" を押した後、メイン画面で "Cherry Assistant" を選択。
12. モデルに "Halogen Qwen3.8 Flash Next" を選ぶ。
13. チャットを始める。(途中、"許可" を複数回クリックする必要があるかも)

<br>

**次に進みましょう。**

> (NOTE) 以降、AIサーバ(今まで設定してきた Ubuntu 環境の PC) と、クライアント PC (Windows 11) の 2台の PC 上で作業する。<br>
> なお クライアント PC の Windows は、「AIサーバ内、別パーテーションの Windows」では無く、まったく別の PC のことなので注意。

<br>

## 12. SSHトンネルの設定 (ホスト名で接続)

### 12-1. Ubuntu 側 (サーバ) の設定

1. パッケージ avahi-daemon の導入
   ```
   sudo apt update && sudo apt install -y avahi-daemon
   ```

2. 自動起動を有効にし、現在のホスト名を確認
   ```
   sudo systemctl enable --now avahi-daemon
   hostname
   ```

   - Windows 11 側から "<ホスト名>.local" で直接アクセスできる。すなわち仮にホスト名が ubuntu-server だった場合、ubuntu-server.local となる。
(以後、ubuntu-server.local を例として説明)

3. パッケージ openssh-server の導入
   ```
   sudo apt update
   sudo apt install -y openssh-server
   sudo systemctl enable --now ssh
   ```

### 12-2. Windows 11 側 (クライアント) の設定

1. 接続テスト (コマンドプロンプト or PowerShell)
   ```
   ping ubuntu-server.local
   ```

2. OpenSSH サーバーの追加・起動 (PowerShell を **"管理者として実行"**)
    - 以下の複数行をまとめて実行する。
      ```
      Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
      Start-Service sshd
      Set-Service -Name sshd -StartupType 'Automatic'
      ```

3. SSH トンネルの実行 (コマンドプロンプト or PowerShell)
   ```
   ssh -N -L 8731:localhost:8731 <ユーザー名>@ubuntu-server.local
   ```

    - パスワードを聞かれるので、Ubuntu の方のパスワードを入れる。
    - 立ち上げたままとしておくこと。(最小化しておくことは OK)
    - **バッチファイルにしておくと便利。**

## 13. チャットによる動作確認 (クライアント側<br>　 Windows 上)

- こちらも、Cherry Studio を使う。
   - halogen-flash-server を起動しておくこと。(10-1. や 10-4-1. を参照)
   - "SSH トンネルの実行" をしておくこと。(12-2. の 3. を参照)

1. 下記のページを開く。<br>
   <https://cherryai.com/download>
2. "Windows・x64" > "Download Windows Standard" ボタンをクリック。
3. ダウンロードしたファイルを開いて、"インストール" をクリック。
4. Cherry Studio を最初に起動したときは、"Connect CherryIN" と "Set up another provider" のどちらかを選ぶ必要があるので、
"Set up another provider" を選択。
5. "設定" ボタンをクリック。
6. モデルプロバイダー から "OpenAI" を選択し、下記を入力。
    - API キー： 任意の文字列 (例： dummy)
    - API ホスト： http://localhost:8731/v1
7. "Models" > "Sync models" 右の "+" ボタンをクリックし、下記を入力。
    - Model ID： halogen
    - Model Name： Halogen Qwen3.8 Flash Next
    - Group Name： halogen
8. 画面右上のトグルボタンを ON にして、"Next "ボタンをクリック。
9. 次の画面で全て "Halogen Qwen3.8 Flash Next" を選んで、"Get Started" ボタンを押す。
10. 左下の "Setting" ボタンをクリックし、"General" > "Interface language" を "日本語" にする。
11. "戻る" を押した後、メイン画面で "Cherry Assistant" を選択。
12. モデルに "Halogen Qwen3.8 Flash Next" を選ぶ。
13. Windows 版では表示文字のフォントが中国っぽいので、"設定" ボタン > "外観" > "フォント設定" の "グローバルフォント" を
"Noto Sans JP" 等に変更して、"戻る" を押す。
14. チャットを始める。(途中、"許可" を複数回クリックする必要があるかも)

## 14. Cline (VS Code 拡張機能版) のインストール＆設定<br>　 (クライアント Windows の VS Code 上)

- Visual Studio Code (以後 VS Code) は既にインストール済みとする。
- Cline は "IDE 拡張機能版" の他に、CLI 版 や デスクトップ版 等がある。また "IDE 拡張機能版" も各<br>
IDE 毎に分かれているが、ここでは VS Code 版 を使う。

### 14-1. VS Code の起動

- VS Code を起動する。以下はその VS Code 上での操作となる。

### 14-2. Cline のインストール

1. "拡張機能" ボタンをクリックして、拡張機能ビューを開く。
2. 上部の検索バーに Cline と入力。
3. Marketplace 識別子が saoudrizwan.claude-dev となっている Cline にページで、"インストール" ボタンをクリック。
4. インストールが完了すると、左側のアクティビティバーにロボットのような Cline のアイコンが追加される。

### 14-3. Cline の API 接続設定

1. 左バーの "Clineアイコン" をクリックする。
2. 最初に "How will you use Cline?" のページが表示されるので、"Bring my own API key" を選択し、"Continue" ボタンを押す。
3. "Configure your provider" のページでは、下記のように設定し、"Continue" ボタンを押す。
    - API Provider： "OpenAI Compatible" を選択
    - Base URL： http://localhost:8731/v1
    - OpenAI Compatible API Key： dummy 等
    - Model ID： halogen-qwen3.8-flash-next
4. "Try ClinePass" はそのまま閉じる。
5. チャットを開始する。(Plan または Act)
    - halogen-flash-server を起動しておくこと。(10-1. や 10-4-1. を参照)
    - "SSH トンネルの実行" をしておくこと。(12-2. の 3. を参照)

<br>

**これで、**(サーバクライアント方式の) **ローカル LLM によるコード生成 の作業が出来るようになりました。**
(マトモに使えるかどうかは、これから検証予定。。。)
<br>

**それでは、良い AI 生活を！！**
