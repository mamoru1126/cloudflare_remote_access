# cloudflare_remote_access

離れた場所にあるPCへ、Cloudflare Tunnelを使ってSSHで接続するための手順書です。接続先PCも手元のPCもUbuntuであることを前提にしています。

接続先PCの`cloudflared`がCloudflareへ外向きに接続し、手元のPCはCloudflareを経由して入ります。そのため、ルーターのポート開放も固定IPも要りません。SSHの手前で、Cloudflare Accessが接続する人の本人確認をします。

## 始める前に

必要なものは次のとおりです。

- Cloudflareのアカウント
- Cloudflareに追加済みで、有効になっている自分のドメイン
- 接続先PCと手元のPCの両方で、`sudo`が使えるユーザー

接続先PCを直接操作できるうちに、手順7まで済ませておくのが安全です。途中で設定を間違えると、離れた場所からは直せなくなることがあります。

手順の中の次の値は、自分のものに置き換えてください。

| 手順書の表記 | 置き換える値 |
| --- | --- |
| `ssh.example.com` | SSH用のホスト名（自分のドメインのサブドメイン） |
| `your_user` | 接続先PCのログインユーザー名 |
| `you@example.com` | 接続を許可するメールアドレス |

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

`cloudflared`は同じPCの中からSSHサーバーにつなぐので、`ufw`で22番ポートを開ける必要はありません。

## 2. cloudflaredをインストールする（両方のPC）

```bash
sudo apt-get update
sudo apt-get install -y curl
sudo mkdir -p --mode=0755 /usr/share/keyrings
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' | sudo tee /etc/apt/sources.list.d/cloudflared.list
sudo apt-get update
sudo apt-get install -y cloudflared
```

バージョンが表示されれば完了です。

```bash
cloudflared --version
```

## 3. トンネルを作る（ダッシュボードと接続先PC）

1. Cloudflareのダッシュボードで**Networking > Tunnels**を開き、**Create Tunnel**を選ぶ
2. 名前（例: `remote-pc`）を入力し、**Create Tunnel**を選ぶ
3. **Setup Environment**で、接続先PCのOSとアーキテクチャを選ぶ
4. **Install and Run**に表示されたコマンドのうち、次の形の行を接続先PCで実行する（インストールは手順2で済んでいます）

   ```bash
   sudo cloudflared service install <TUNNEL_TOKEN>
   ```

5. 接続されたら**Continue**を選び、トンネルの状態が`Healthy`になっていることを確認する

これで`cloudflared`がサービスとして登録され、接続先PCを再起動しても自動でつながります。

> [!WARNING]
> `<TUNNEL_TOKEN>`を知っている人は、誰でもこのトンネルを動かせます。このリポジトリにコミットしたり、人に見せたりしないでください。漏れた場合は、トンネルを作り直してください。

## 4. 接続できる人を絞る（ダッシュボード）

必ず手順5より先に行います。Accessの設定がないまま公開すると、SSHのログイン画面に誰でも到達できてしまいます。

1. **Zero Trust > Access controls > Applications**を開く（初めて使うときは、チーム名とプランの選択、支払い情報の入力を求められます。Freeプランなら課金はされません）
2. **Create new application**を選び、続けて**Self-hosted and private**を選ぶ
3. **Add public hostname**で`ssh.example.com`を指定する
4. **Access policies**で、自分だけを許可するポリシーを作る

   | 項目 | 値 |
   | --- | --- |
   | Action | `Allow` |
   | Rule type | `Include` |
   | Selector | `Emails` |
   | Value | `you@example.com` |

5. 使うログイン方法を選ぶ
6. **Session Duration**で、ログインの有効期間を選ぶ
7. **Create**を選ぶ

ログイン方法は、新しく作った組織ならCloudflareアカウントでのログインが最初から使えます。その場合、`you@example.com`はCloudflareアカウントのメールアドレスにします。メールに届く使い捨てコードを使いたいときは、先に**Zero Trust > Integrations > Identity providers**で**One-time PIN**を追加します。

設定するときは、次の2点に注意してください。

- `Include`に`Everyone`を入れない（誰でも通れるようになります）
- **Binding Cookie**を有効にしない（SSHがつながらなくなります）

## 5. SSHを公開する（ダッシュボード）

1. **Networking > Tunnels**で、手順3のトンネルを選ぶ
2. **Routes**タブで**Add route**を選び、続けて**Published application**を選ぶ
3. ホスト名に、手順4と同じ`ssh.example.com`を指定する
4. サービスの種類に**SSH**、接続先に`localhost:22`を指定する（URLだけを入力する画面なら`ssh://localhost:22`）
5. **Add route**を選ぶ

## 6. 接続する（手元のPC）

`cloudflared`の場所を確認します。

```bash
command -v cloudflared
```

`~/.ssh/config`に次の内容を追記します。`cloudflared`のパスは、上の結果に合わせてください。

```sshconfig
Host ssh.example.com
    ProxyCommand /usr/bin/cloudflared access ssh --hostname %h
```

接続します。

```bash
ssh your_user@ssh.example.com
```

初回は、次の2つを求められます。

1. ブラウザでのログイン：手順4で許可したメールアドレスで認証します。ブラウザが開かないときは、ターミナルに表示されたURLを開いてください。
2. ホスト鍵の確認：表示された指紋が、接続先PCで次のコマンドを実行した結果と同じなら、`yes`と入力します。

   ```bash
   ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
   ```

## 7. パスワード認証を止める（推奨）

鍵で入れるようにしてから、パスワードでのログインを無効にします。

### 鍵を登録する（手元のPC）

`~/.ssh/id_ed25519`がすでにある場合、1行目は不要です。

```bash
ssh-keygen -t ed25519
ssh-copy-id your_user@ssh.example.com
```

もう一度接続し、接続先PCのログインパスワードを聞かれずに入れることを確認します。

```bash
ssh your_user@ssh.example.com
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

この方式のSSH接続は最長8時間で、それより早く切れることもあります。切れて困る処理は`tmux`の中で動かしてください。長時間つなぎ続ける用途には、公式は[Client-to-Tunnel](https://developers.cloudflare.com/tunnel/concepts/routing/)という別の方式を勧めています。

### cloudflaredを更新する

接続先PCでは、更新したあとにサービスを再起動します。

```bash
sudo apt-get update
sudo apt-get install -y --only-upgrade cloudflared
sudo systemctl restart cloudflared
```

SSH越しに再起動すると、その接続はいったん切れます。少し待ってからつなぎ直してください。手元のPCでは、3行目は不要です。

## うまくいかないとき

### websocket: bad handshakeと表示される

接続先PCまで通信が届いていません。まず、接続先PCで`cloudflared`の状態とログを確認します。

```bash
systemctl status cloudflared --no-pager
sudo journalctl -u cloudflared -n 50 --no-pager
```

サービスが動いているなら、ダッシュボードで次の点を確認します。

- トンネルの状態が`Healthy`になっているか（`Down`は停止中、`Inactive`は一度も接続していない状態）
- Accessのアプリで、**Binding Cookie**が有効になっていないか
- ドメインの**SSL/TLS > Overview**で、暗号化モードが`Off`になっていないか
- ドメインでWebSocketsが有効になっているか
- Super Bot Fight Modeを使っている場合、**Definitely automated**が`Allow`になっているか

### そのほかの症状

| 症状 | 確認すること |
| --- | --- |
| トンネルが`Healthy`にならない | 接続先PCのネットワークが、外向きの7844番ポートを塞いでいないか |
| `cloudflared`が見つからないと表示される | `~/.ssh/config`のパスが、`command -v cloudflared`の結果と同じか |
| ブラウザでのログインを拒否される | ログインしたメールアドレスが、手順4のポリシーと同じか |
| `Permission denied (publickey)`と表示される | ユーザー名が正しいか、手順7の`ssh-copy-id`が済んでいるか |
| 操作していないと切れる | `~/.ssh/config`の`Host`の設定に`ServerAliveInterval 30`を足す |
| `apt-get update`で署名エラーになる | 署名鍵が2025年10月に更新されているため、手順2の鍵の取得からやり直す |

## 参考

Cloudflareの公式ドキュメント（2026年12月25日に確認）をもとにしています。ダッシュボードの画面名は変わることがあります。

- [cloudflaredを使ったSSH接続](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/use-cases/ssh/ssh-cloudflared-authentication/)
- [トンネルの作成](https://developers.cloudflare.com/tunnel/get-started/)
- [Zero Trustの初期設定](https://developers.cloudflare.com/cloudflare-one/setup/)
- [Accessのアプリ登録](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/)
- [Accessのポリシー](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)
- [One-time PIN](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/one-time-pin/)
- [よくあるエラー](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/troubleshoot-tunnels/common-errors/)
- [cloudflaredのパッケージ配布ページ](https://pkg.cloudflare.com/index.html)
