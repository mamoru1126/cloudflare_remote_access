# 独自ドメインを使ってSSHで接続する

離れた場所にあるPCへ、自分のドメインとCloudflare Tunnelを使ってSSHで接続するための手順書です。接続先PCも手元のPCもUbuntuであることを前提にしています。ドメインを使わない方法は[README](README.md)にあります。

接続先PCの`cloudflared`がCloudflareへ外向きに接続し、手元のPCはCloudflareを経由して入ります。そのため、ルーターのポート開放も固定IPも要りません。SSHの手前で、Cloudflare Accessが接続する人の本人確認をします。

## 始める前に

必要なものは次のとおりです。

- Cloudflareのアカウント（メールアドレスの確認が済んでいるもの）
- ドメイン代（`.com`なら、2026年12月の時点で1年あたり約11ドル）
- 接続先PCと手元のPCの両方で、`sudo`が使えるユーザー

接続先PCを直接操作できるうちに、手順8まで済ませておくのが安全です。途中で設定を間違えると、離れた場所からは直せなくなることがあります。

手順の中の次の値は、自分のものに置き換えてください。

| 手順書の表記 | 置き換える値 |
| --- | --- |
| `example.com` | 手順1で取得するドメイン |
| `ssh.example.com` | SSH用のホスト名（取得したドメインの前に`ssh.`を付けたもの） |
| `your_user` | 接続先PCのログインユーザー名 |

## 1. ドメインを取得する

CloudflareのRegistrar（ドメイン登録サービス）で取るのが簡単です。`.jp`のようにCloudflareで扱っていないドメインを使いたい場合は、ほかの会社で取得してからCloudflareに追加します。

### Cloudflareで取得する場合

取得したドメインは最初からCloudflareのDNSを使うので、ネームサーバーの設定は要りません。

1. ダッシュボードで**Register domains**のページを開く
2. 欲しいドメイン名を入力して**Search**を選び、買いたいドメインの**Purchase**を選ぶ
3. **Payment option**で年数を選ぶ
4. 連絡先を入力する（半角の英数字しか使えないので、氏名と住所はローマ字で書く）
5. 支払い方法を選び、規約と金額を確認して**Complete purchase**を選ぶ
6. メールアドレスの確認を求めるメールが届いたら、案内に従って確認を済ませる

購入する前に、次の点を知っておいてください。

- 登録が完了すると返金されません。つづりを確認してから購入してください。
- 自動更新は、初期設定で有効になっています。使うのをやめるときは無効にします。
- メールアドレスの確認を済ませないと、ドメインが停止されます。
- 連絡先の個人情報は、ドメインの管理元が認める範囲で非公開になります。

### ほかの会社で取得する場合

1. 好きな会社でドメインを取得する
2. Cloudflareのダッシュボードで**Domains**を開き、**Onboard a domain**を選ぶ
3. ドメイン名を入力して**Continue**を選び、Freeプランを選ぶ
4. DNSレコードの一覧を確認する（取得したばかりで、サイトやメールに使っていないなら、空でも問題ありません）
5. ドメインを取得した会社の管理画面で、DNSSECが有効なら無効にする
6. 同じ管理画面で、もとのネームサーバーを消し、Cloudflareに表示された2つのネームサーバーを設定する
7. Cloudflareの**Domains**で、ドメインが`Active`になるのを待つ（最大で24時間かかります）

ネームサーバーが切り替わったかどうかは、次のコマンドで確認できます。

```bash
nslookup -type=ns example.com 1.1.1.1
```

## 2. SSHサーバーを動かす（接続先PC）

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

## 3. cloudflaredをインストールする（両方のPC）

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

## 4. トンネルを作る（ダッシュボードと接続先PC）

1. Cloudflareのダッシュボードで**Networking > Tunnels**を開き、**Create Tunnel**を選ぶ
2. 名前（例: `remote-pc`）を入力し、**Create Tunnel**を選ぶ
3. **Setup Environment**で、接続先PCのOSとアーキテクチャを選ぶ
4. **Install and Run**に表示されたコマンドのうち、次の形の行を接続先PCで実行する（インストールは手順3で済んでいます）

   ```bash
   sudo cloudflared service install <TUNNEL_TOKEN>
   ```

5. 接続されたら**Continue**を選び、トンネルの状態が`Healthy`になっていることを確認する

これで`cloudflared`がサービスとして登録され、接続先PCを再起動しても自動でつながります。

> [!WARNING]
> `<TUNNEL_TOKEN>`を知っている人は、誰でもこのトンネルを動かせます。このリポジトリにコミットしたり、人に見せたりしないでください。漏れた場合は、トンネルを作り直してください。

## 5. 接続できる人を絞る（ダッシュボード）

必ず手順6より先に行います。Accessの設定がないまま公開すると、SSHのログイン画面に誰でも到達できてしまいます。

1. **Zero Trust > Access controls > Applications**を開く（初めて使うときは、チーム名とプランの選択、支払い情報の入力を求められます。Freeプランなら課金はされません）
2. **Create new application**を選び、続けて**Self-hosted and private**を選ぶ
3. **Add public hostname**で`ssh.example.com`を指定する
4. **Access policies**で、自分だけを許可するポリシーを作る

   | 項目 | 値 |
   | --- | --- |
   | Action | `Allow` |
   | Rule type | `Include` |
   | Selector | `Emails` |
   | Value | 自分のメールアドレス |

5. 使うログイン方法を選ぶ
6. **Session Duration**で、ログインの有効期間を選ぶ
7. **Create**を選ぶ

ログイン方法は、新しく作った組織ならCloudflareアカウントでのログインが最初から使えます。その場合、ポリシーにはCloudflareアカウントのメールアドレスを書きます。メールに届く使い捨てコードを使いたいときは、先に**Zero Trust > Integrations > Identity providers**で**One-time PIN**を追加します。

設定するときは、次の2点に注意してください。

- `Include`に`Everyone`を入れない（誰でも通れるようになります）
- **Binding Cookie**を有効にしない（SSHがつながらなくなります）

## 6. SSHを公開する（ダッシュボード）

1. **Networking > Tunnels**で、手順4のトンネルを選ぶ
2. **Routes**タブで**Add route**を選び、続けて**Published application**を選ぶ
3. ホスト名に、手順5と同じ`ssh.example.com`を指定する
4. サービスの種類に**SSH**、接続先に`localhost:22`を指定する（URLだけを入力する画面なら`ssh://localhost:22`）
5. **Add route**を選ぶ

## 7. 接続する（手元のPC）

`cloudflared`の場所を確認します。

```bash
command -v cloudflared
```

`~/.ssh/config`に次の内容を追記します。`cloudflared`のパスは、上の結果に合わせてください。

```sshconfig
Host ssh.example.com
    User your_user
    ServerAliveInterval 30
    ProxyCommand /usr/bin/cloudflared access ssh --hostname %h
```

接続します。

```bash
ssh ssh.example.com
```

初回は、次の2つを求められます。

1. ブラウザでのログイン：手順5で許可したメールアドレスで認証します。ブラウザが開かないときは、ターミナルに表示されたURLを開いてください。
2. ホスト鍵の確認：表示された指紋が、接続先PCで次のコマンドを実行した結果と同じなら、`yes`と入力します。

   ```bash
   ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
   ```

## 8. パスワード認証を止める（推奨）

鍵で入れるようにしてから、パスワードでのログインを無効にします。

### 鍵を登録する（手元のPC）

`~/.ssh/id_ed25519`がすでにある場合、1行目は不要です。

```bash
ssh-keygen -t ed25519
ssh-copy-id ssh.example.com
```

もう一度接続し、接続先PCのログインパスワードを聞かれずに入れることを確認します。

```bash
ssh ssh.example.com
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

### ドメインの期限を切らさない

期限が切れると、このホスト名では接続できなくなります。自動更新を有効にしたまま、支払い方法が使える状態になっているかをときどき確認してください。

### 接続先PCをスリープさせない

スリープするとつながらなくなります。次のコマンドで無効にできます。元に戻すときは、`mask`を`unmask`に変えて実行します。

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

### 長い処理はtmuxの中で動かす

公式ドキュメントでは、Cloudflare Oneを通したSSHのような長時間の接続は最長8時間とされています。それより早く切れることもあるので、切れて困る処理は`tmux`の中で動かしてください。

### cloudflaredを更新する

接続先PCでは、更新したあとにサービスを再起動します。SSH越しに行うと途中で接続が切れることがあるので、`tmux`の中で実行してください。

```bash
sudo apt-get update
sudo apt-get install -y --only-upgrade cloudflared
sudo systemctl restart cloudflared
```

手元のPCでは、3行目は不要です。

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
| ドメインが`Active`にならない | ネームサーバーの設定に間違いがないか、DNSSECを無効にしたか（反映に最大24時間） |
| ホスト名が見つからないと表示される | 手順6の公開が済んでいるか、ドメインが`Active`になっているか |
| トンネルが`Healthy`にならない | 接続先PCのネットワークが、外向きの7844番ポートを塞いでいないか |
| `cloudflared`が見つからないと表示される | `~/.ssh/config`のパスが、`command -v cloudflared`の結果と同じか |
| ブラウザでのログインを拒否される | ログインしたメールアドレスが、手順5のポリシーと同じか |
| `Permission denied (publickey)`と表示される | `your_user`が正しいか、手順8の`ssh-copy-id`が済んでいるか |
| `apt-get update`で署名エラーになる | 署名鍵が2025年10月に更新されているため、手順3の鍵の取得からやり直す |

## 参考

Cloudflareの公式ドキュメント（2026年12月25日に確認）をもとにしています。ダッシュボードの画面名やドメインの価格は変わることがあります。

- [ドメインの新規登録](https://developers.cloudflare.com/registrar/get-started/register-domain/)
- [Cloudflareで取得できるドメインの一覧](https://www.cloudflare.com/ja-jp/tld-policies)
- [ほかの会社で取得したドメインの追加](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/)
- [cloudflaredを使ったSSH接続](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/use-cases/ssh/ssh-cloudflared-authentication/)
- [トンネルの作成](https://developers.cloudflare.com/tunnel/get-started/)
- [Zero Trustの初期設定](https://developers.cloudflare.com/cloudflare-one/setup/)
- [Accessのアプリ登録](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/)
- [Accessのポリシー](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)
- [One-time PIN](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/one-time-pin/)
- [よくあるエラー](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/troubleshoot-tunnels/common-errors/)
- [cloudflaredのパッケージ配布ページ](https://pkg.cloudflare.com/index.html)
