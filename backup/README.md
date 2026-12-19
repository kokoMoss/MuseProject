# suyapi-pi 設定バックアップ／復元HowTo

Raspberry Pi 5「suyapi-pi」の設定一式バックアップ。毎週自動更新される。
**秘密鍵・トークン・パスワードは含まれない**（意図的に除外）。
公開リポジトリに置いて安全なものだけが入っている。

- `pi-config-backup.tar.gz` — systemd unit、スクリプト、パイプラインコード、
  nftables、sshd設定（ListenAddressのIPは伏せ字）
- `manifest.txt` — 採取日時、OS、Ollama/Pythonバージョン、pip freeze

## 復元手順（新規Pi・再インストール時）

前提: Raspberry Pi OS Lite相当（Debian系64bit）、NVMe/SSD、有線LAN。
順序が大事。特にSSHとファイアウォールは締め出しに注意。

1. **OS初期設定**: hostnameを `suyapi-pi`、timezone `Asia/Tokyo`。
   管理用ユーザー（鍵認証、sudo可）を用意し、SSH公開鍵を登録する。
2. **Tailscale**: インストールしてtailnetに参加し、管理コンソールで
   このデバイスの **key expiryを無効化**する。
3. **ユーザー作成**: `suyapi-agent`（nologin、サービス実行用）、
   グループ `muse`、各エージェントユーザー（suyapi / ciel）。
4. **共有ワークスペース**: `/home/Muse` を作り、tarball内の
   `etc/home-claude-README.md` の権限表どおりに agents/shared/projects/
   archive/tmp を作成する。
5. **Python環境**: `/srv/suyapi/venv` を作り、manifest.txtのpip freeze
   どおりに httpx / feedparser / pydantic / beautifulsoup4 を入れる。
6. **Ollama**: 公式arm64 tarballを入れ、tarball内の `ollama.service`
   （127.0.0.1:11434のみ、モデルは `/srv/suyapi/models/ollama`）で起動。
   モデル `qwen3.5:4b` をpullする。**負荷対策を先に入れること**:
   governor schedutil＋最大2.0GHz（cpufreq-schedutil）、
   パイプライン側 num_thread=2 / think=false。高負荷で落ちた実績あり。
7. **プロジェクト配置**: tarball内 `projects/` のコードを
   `/home/Muse/suyapi/projects/` 配下へ戻し、out/ を作る。
   suyapi-agentが書けるようACL/権限を付ける。
8. **GitHubデプロイキー再発行**: Pi上で新しい鍵ペアを作り
   （`/srv/suyapi/state/ssh/id_ed25519_github`、suyapi-agent所有・600）、
   公開鍵をリポジトリ Settings → Deploy keys に **write access付き**で
   登録し直す。古い鍵は削除する。秘密鍵はバックアップに無いので再発行必須。
9. **systemd unit配置**: tarball内 `systemd/` を `/etc/systemd/system/` へ、
   `scripts/` を `/usr/local/sbin/` へ。daemon-reload後、
   suyapi-firewall / suyapi-health.timer / news-pipeline.timer /
   miku-events.timer / suyapi-health-publish.timer / suyapi-backup.timer
   をenableする。
10. **ファイアウォール**: `etc/nftables.conf` を `/etc/suyapi/` へ。
    適用前に、SSHがTailscale経由で入れることを確認する
    （LANからはSSH不可が仕様。pingも通らない）。
11. **sshd硬化**: `etc/10-suyapi.conf.redacted` の `<TAILSCALE_IP>` を
    新しいTailscale IPに置き換えて `/etc/ssh/sshd_config.d/10-suyapi.conf`
    へ。`ssh.service.d/10-wait-tailscale.conf`（起動時にTailscale IP付与を
    待つ）と `wait-tailscale-addr.sh` も必ず入れる。
    これが無いと再起動後にSSHが部分bindで死ぬ（実績あり）。
    `sshd -t` で検証してからreloadし、別セッションで再接続確認する。
12. **自己診断**: journal永続化（Storage=persistent）、
    suyapi-health.timer有効化、ハードウェアwatchdog
    （RuntimeWatchdogSec=30s）を設定する。
13. **動作確認**: ニュースパイプラインを1回手動実行し、温度
    （75℃前後まで・throttled=0x0）とGitHub push、Pages配信を確認する。

## 注意

- 電源は純正27W推奨。高負荷時のダウンは熱/電源が最有力だった。
- 自動更新（unattended-upgrades）は有効だが自動再起動はしない。
  カーネル更新後は手動再起動＋SSH自動復旧確認をすること。
- Issue作成用トークン（任意）はバックアップに無い。再発行する場合は
  fine-grained PATで、このリポジトリのIssues書き込みのみに絞り、
  `/srv/suyapi/state/github-issue-token`（600、suyapi-agent所有）に置く。
