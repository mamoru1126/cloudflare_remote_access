# cloudflare_remote_access

離れた場所にあるPCへ、Cloudflareを使ってSSHで接続するための手順書です。方法は2つあり、どちらも接続先PCと手元のPCがUbuntuであることを前提にしています。

## どちらの方法を使うか

| 比べる点 | Cloudflare Mesh | 独自ドメイン |
| --- | --- | --- |
| 手順書 | このページの続き | [with-domain.md](with-domain.md) |
| 費用 | 無料（50ノード・50ユーザーまで） | ドメイン代（`.com`で1年あたり約11ドル） |
| 手元のPCに入れるもの | Cloudflare One Client | `cloudflared` |
| 接続先の指定 | 割り当てられたIPアドレス | 自分で決めたホスト名 |
| 本人確認 | PCを登録するとき | 接続するとき（有効期間が切れるたびにブラウザで） |
| 提供状況 | ベータ版 | 正式版 |

ドメインを買う予定がなければ、Cloudflare Meshで足ります。自分で決めたホスト名でつなぎたいときや、正式版のサービスだけで組みたいときは、独自ドメインの方法を使ってください。

## Cloudflare Meshを使う方法

Cloudflare Meshは、登録した機器どうしをCloudflare経由でつなぐプライベートネットワークです。機器ごとに専用のIPアドレス（Mesh IP）が割り当てられ、手元のPCがどこにあっても、そのアドレスへSSHできます。ルーターのポート開放も固定IPも要りません。Mesh IPには、同じMeshに登録した機器からしか届きません。

50ノード・50ユーザーまで無料で使えます。2026年12月の時点ではベータ版です。

## 始める前に

必要なものは次のとおりです。

- Cloudflareのアカウント
- 接続先PC：Ubuntu 22.04、24.04、26.04のいずれか（64ビットのIntel/AMDまたはARM）
- 手元のPC：上のいずれかのUbuntuで、ブラウザが使えるもの
- 両方のPCで、`sudo`が使えるユーザー

接続先PCを直接操作できるうちに、手順7まで済ませておくのが安全です。途中で設定を間違えると、離れた場所からは直せなくなることがあります。

手順の中の次の値は、自分のものに置き換えてください。

| 手順書の表記 | 置き換える値 |
| --- | --- |
| `your-team-name` | 手順3で決めるチーム名 |
| `your_user` | 接続先PCのログインユーザー名 |
| `100.96.0.10` | 接続先PCのMesh IP（手順4で確認） |

## 1. SSHサーバーを動かす（接続先PC）

```bash
sudo apt-get update
sudo apt-get install -y openssh-server
sudo systemctl enable --now ssh
```

動いていれば、次のコマンドが`active`を返します。

```bash
systemctl is-active ssh
```

ファイアウォールの状態も確認します。

```bash
sudo ufw status
```

`active`と表示された場合だけ、Meshからの接続を許可します。

```bash
sudo ufw allow from 100.96.0.0/12 to any port 22 proto tcp
```

## 2. パッケージの配布元を登録する（両方のPC）

```bash
sudo apt-get update
sudo apt-get install -y curl gnupg lsb-release
curl -fsSL https://pkg.cloudflareclient.com/pubkey.gpg | sudo gpg --yes --dearmor --output /usr/share/keyrings/cloudflare-warp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/cloudflare-warp-archive-keyring.gpg] https://pkg.cloudflareclient.com/ $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/cloudflare-client.list
sudo apt-get update
```

## 3. Zero Trustを準備する（ダッシュボード）

すでにZero Trustを使っている場合は、**Zero Trust > Settings**でチーム名を確認し、手順4に進んでください。

1. Cloudflareのダッシュボードで**Zero Trust**を開く
2. チーム名を決めて入力する（手順5で使うので控えておく）
3. Freeプランを選び、支払い情報を入力する（Freeプランでも入力は必要ですが、課金はされません）

## 4. 接続先PCをMeshに登録する

### ノードを作る（ダッシュボード）

1. **Networking > Mesh**を開き、**Add participant > Add node**を選ぶ
2. 名前（例: `remote-pc`）を入力し、**Create node**を選ぶ
3. **Linux**または**Debian / Ubuntu**を選び、表示されたコマンドをコピーする（トークンは画面上では伏せ字ですが、コピーしたコマンドには入っています）

### インストールして登録する（接続先PC）

```bash
sudo apt-get install -y cloudflare-mesh
```

`<MESH_NODE_TOKEN>`を、コピーしたコマンドに入っているトークンに置き換えて実行します。`--accept-tos`は、利用規約に同意するという指定です。

```bash
sudo warp-cli --accept-tos connector new <MESH_NODE_TOKEN>
sudo warp-cli --accept-tos connect
```

次のコマンドで`Status update: Connected`と表示されれば、つながっています。

```bash
warp-cli status
```

ダッシュボードの**Networking > Mesh**でも、接続先PCが`Online`になっていることを確認し、表示されている**Mesh IP**を控えます。接続先PCを再起動しても、自動でつながり直します。

> [!WARNING]
> トークンを知っている人は、別の機器をこのノードとして登録できます。このリポジトリにコミットしたり、人に見せたりしないでください。漏れた場合は、ダッシュボードでノードを削除して作り直してください。

## 5. 手元のPCをMeshに登録する

### 登録できる人を絞る（ダッシュボード）

Meshに登録した機器は、どれも接続先PCに届きます。登録を許可する相手は最初のノードを作ったときに自動で設定されるので、自分だけになっているかを必ず確認してください。

1. **Zero Trust > Team & Resources > Devices > Device profiles > Management**を開く
2. **Device enrollment permissions**の**Manage**を選ぶ
3. **Policies**タブで、許可する相手が自分のメールアドレスだけになっているか確認する。違っていれば、次の内容のポリシーに直す

   | 項目 | 値 |
   | --- | --- |
   | Action | `Allow` |
   | Rule type | `Include` |
   | Selector | `Emails` |
   | Value | 自分のメールアドレス |

4. **Login methods**タブで、使うログイン方法が選ばれているか確認する

### クライアントを入れて登録する（手元のPC）

接続先PCとはパッケージ名が違います。

```bash
sudo apt-get install -y cloudflare-warp
```

登録します。このコマンドには`sudo`を付けません。

```bash
warp-cli registration new your-team-name
```

ブラウザが開くので、許可したメールアドレスでログインし、成功画面で**Open Link**を選びます。そのあと接続します。

```bash
warp-cli connect
warp-cli status
```

ダッシュボードの**Networking > Mesh**で、手元のPCも`Online`になっていれば完了です。

手元の機器がWindows、macOS、スマートフォンの場合は、**Add participant > Add device**の案内からアプリを入れ、同じチーム名でログインします。

## 6. 接続する（手元のPC）

接続先PCのSSHに届くか確認します。`succeeded`と表示されれば届いています。

```bash
nc -vz 100.96.0.10 22
```

`~/.ssh/config`に次の内容を追記します。

```sshconfig
Host remote-pc
    HostName 100.96.0.10
    User your_user
    ServerAliveInterval 30
```

接続します。

```bash
ssh remote-pc
```

初回はホスト鍵の確認を求められます。表示された指紋が、接続先PCで次のコマンドを実行した結果と同じなら、`yes`と入力します。

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

## 7. パスワード認証を止める（推奨）

鍵で入れるようにしてから、パスワードでのログインを無効にします。

### 鍵を登録する（手元のPC）

`~/.ssh/id_ed25519`がすでにある場合、1行目は不要です。

```bash
ssh-keygen -t ed25519
ssh-copy-id remote-pc
```

もう一度接続し、接続先PCのログインパスワードを聞かれずに入れることを確認します。

```bash
ssh remote-pc
```

### パスワード認証を無効にする（接続先PC）

設定ファイルを新しく作ります。

```bash
sudo nano /etc/ssh/sshd_config.d/10-key-only.conf
```

次の2行を書いて保存します。

```text
PasswordAuthentication no
KbdInteractiveAuthentication no
```

書式を確認します。何も表示されなければ問題ありません。エラーが出たら、直すまで先に進まないでください。

```bash
sudo sshd -t
```

設定を反映し、有効になっている値を確認します。

```bash
sudo systemctl restart ssh
sudo sshd -T | grep -E '^(passwordauthentication|kbdinteractiveauthentication)'
```

両方が`no`なら完了です。いまの接続は閉じずに、別のターミナルから新しく入れることを確認してください。

## 運用メモ

### 接続先PCをスリープさせない

スリープするとつながらなくなります。次のコマンドで無効にできます。元に戻すときは、`mask`を`unmask`に変えて実行します。

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

### 長い処理はtmuxの中で動かす

公式ドキュメントでは、Cloudflare Oneを通したSSHのような長時間の接続は最長8時間とされています。それより早く切れることもあるので、切れて困る処理は`tmux`の中で動かしてください。

### 更新する

接続先PCでは次のとおりです。SSH越しに更新すると途中で接続が切れることがあるので、`tmux`の中で実行してください。

```bash
sudo apt-get update
sudo apt-get install -y --only-upgrade cloudflare-mesh
```

手元のPCでは、`cloudflare-mesh`を`cloudflare-warp`に変えて実行します。

## うまくいかないとき

### Onlineにならない

そのPCで状態を確認します。

```bash
warp-cli status
```

`Connected`でなければ、つなぎ直します。

```bash
warp-cli connect
```

それでもつながらない場合は、そのPCがいるネットワークのファイアウォールが、Cloudflareへの通信を塞いでいないか確認してください。

### 両方がOnlineなのにSSHできない

まず、接続先PCで手順1の内容（SSHサーバーが動いているか、`ufw`で許可しているか）を確認します。

次の設定は、新しいアカウントなら最初のノードを作るときに自動で入ります。以前からZero Trustを使っていたアカウントでは上書きされないので、自分で確認してください。

- 両方のPCが、同じCloudflareアカウントに登録されているか
- **Zero Trust > Traffic controls > Traffic settings**で**Allow Secure Web Gateway to proxy traffic**が有効になり、**TCP**が選ばれているか
- **Allow all Cloudflare One traffic to reach enrolled devices**と**Assign a unique IP address to each device**が有効になっているか
- デバイスプロファイルのSplit TunnelsがIncludeモードなら、`100.96.0.0/12`が入っているか
- Split TunnelsがExcludeモードなら、`100.96.0.0/12`も`100.64.0.0/10`も入っていないか

### そのほかの症状

| 症状 | 確認すること |
| --- | --- |
| `ping`だけ通らない | `ping`には別の設定（ICMPのプロキシ）が必要なので、手順6の`nc`で確認する |
| ブラウザでのログインを拒否される | ログインしたメールアドレスが、手順5のポリシーと同じか |
| ログインしたのに登録されない | 成功画面で**Open Link**を選んだか、`warp-cli registration show`に登録内容が出るか |
| `Permission denied (publickey)`と表示される | `your_user`が正しいか、手順7の`ssh-copy-id`が済んでいるか |
| つながるが、大きな出力や転送で固まる | 両方のPCのネットワークのMTUが1381バイト以上あるか |
| 普段の通信までCloudflareを通る | Split TunnelsがIncludeモードになっているか |

## 参考

Cloudflareの公式ドキュメント（2026年12月25日に確認）をもとにしています。ダッシュボードの画面名は変わることがあります。

- [Cloudflare Meshの始め方](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-mesh/get-started/)
- [LinuxでMeshノードを動かす](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-mesh/guides/run-mesh-on-linux/)
- [2台の機器をMeshでつなぐ](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-mesh/guides/connect-client-devices/)
- [クライアントの手動登録](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/deployment/manual-deployment/)
- [登録できる人の設定](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/warp/deployment/device-enrollment/)
- [Linux用パッケージの配布元](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/download/linux-package-repository/)
- [Zero Trustの初期設定](https://developers.cloudflare.com/cloudflare-one/setup/)
- [Meshのトラブルシューティング](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-mesh/troubleshooting/)
- [Meshの紹介記事（料金）](https://blog.cloudflare.com/mesh/)
