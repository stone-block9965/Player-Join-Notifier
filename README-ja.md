# Player Join Notifier

> [English version](README.md)

他のプレイヤーが参加したときにデスクトップ通知で知らせる、クライアント側のModです。

**別のプレイヤーがMinecraftサーバーに参加する**たびに、OSのデスクトップ通知を表示するクライアント専用のFabric Modです（Linux / Windows / macOS）。

- サーバー側へのインストールは不要で、クライアントだけで動作します
- 追加ライブラリは不要です。LinuxではJavaからD-Busに直接アクセスし、WindowsではJDK組み込みのトレイ通知を使用し、macOSではOSに付属する`osascript`を使用します（`notify-send`などの追加コマンドは不要です）
- サーバーや外部サービスとの通信は一切行いません
- 任意で**ウォッチリスト**（友達だけを対象にする）と**ブロックリスト**、**退出通知**、短い**通知音**を使用できます
- 英語と日本語に対応しています。言語は自動的にゲームの言語に従いますが、`/joinnotify language`またはMod Menuで変更できます
- 設定はゲーム内（`/joinnotify settings ...`）または[Mod Menu](https://modrinth.com/mod/modmenu)（任意）で変更でき、常に永続的に保存されます

## 動作要件

| 項目 | 詳細 |
|---|---|
| Minecraft | Java Edition 26.3 |
| Modローダー | Fabric Loader 0.19.5以降 + Fabric API（`0.165.2+26.3`を使用してビルド） |
| Mod Menu | 任意。設定画面を追加します（26.3用のMod Menu 21.0.0を使用してビルド） |
| Java | 25（Minecraft 26.xで必要） |
| OS | Linux / Windows 10・11 / macOS（下記参照） |

### OSごとの通知方法とテスト状況

| OS | 方法 | テスト状況 |
|---|---|---|
| Linux | D-Busの`org.freedesktop.Notifications`に直接`Notify`を送信します（deepin / CachyOS / KDE Plasmaを想定。この仕様を実装したデーモンなら動作するはずです）。セッションバスのアドレスは`unix:path=...`形式である必要があります（systemdベースのディストリビューションではデフォルト） | 済み（CachyOS） |
| Windows | JDKの`SystemTray` / `TrayIcon.displayMessage`を使用します（Windows 10/11ではトースト通知として表示）。トレイアイコンは通知中のみ表示され、最後の通知から30秒後に削除されます | 実機では未テスト |
| macOS | OSに付属する`osascript`（`display notification`）を実行します | **未テスト** |

- `icon`と`timeoutMillis`が適用されるのは**Linuxのみ**です。WindowsとmacOSでは、通知の見た目と表示時間はOSの設定に従います
- Windows / macOSで通知が表示されない、または表示がおかしい場合は、ログ内の`PlayerJoinNotifier`のWARN行を添えてissueを作成してください

## インストール

### 方法A: Modをダウンロードする（Modrinth / CurseForge / GitHub Releases）

プレイする場合は、ビルド不要です。

1. Minecraft 26.3用の`.jar`をModrinth、CurseForge、またはGitHub Releasesページからダウンロードします
2. インスタンスに[Fabric Loader](https://fabricmc.net/)（0.19.5以降）と[Fabric API](https://modrinth.com/mod/fabric-api)をインストールします
3. jar（およびFabric API）をインスタンスの`mods`フォルダーに入れます
4. ゲームを起動します。初回起動時に設定ファイルが生成されるので、その後サーバーを登録します（「設定」を参照）

### 方法B: ソースからビルドする（GitHubの「Download ZIP」 / `git clone`）

GitHubの**Code → Download ZIP**から入手できるZIPには、すぐに使えるjarではなく、**ソースコード**が含まれています。

1. 下記の「ビルド」に従ってjarをビルドします（`build/libs/player-join-notifier-1.2.0.jar`）
2. そのjarを使って、方法Aの手順2〜4を実行します

## 設定

### 設定ファイル（JSON）

`<ゲームフォルダー>/config/player_join_notifier.json`
（公式ランチャーの場合は、Linuxでは`~/.minecraft/config/`、Windowsでは`%APPDATA%\.minecraft\config\`、macOSでは`~/Library/Application Support/minecraft/config/`です。Prism Launcherなどの場合は、インスタンス内の`minecraft/config/`にあります。）

```json
{
  "enabled": true,
  "servers": [
    "example.com",
    "play.example.net:25566",
    "192.168.1.100:25565",
    "[2001:db8::1]:25565"
  ],
  "title": "",
  "body": "",
  "leaveTitle": "",
  "leaveBody": "",
  "onlyWhenUnfocused": false,
  "notifyOnLeave": false,
  "sound": true,
  "soundVolume": 40,
  "watchlistEnabled": true,
  "watchlist": [],
  "blocklistEnabled": true,
  "blocklist": [],
  "language": "auto",
  "icon": "applications-games",
  "timeoutMillis": 5000,
  "initialSyncGraceTicks": 40,
  "duplicateSuppressSeconds": 3
}
```

| キー | 説明 |
|---|---|
| `enabled` | `false`にすると、すべてのサーバーの通知を停止します |
| `servers` | **通知対象のサーバーのリスト（ホワイトリスト）。** 空の場合は何も通知されません（デフォルト） |
| `title` / `body` | 通知のテキスト。`body`内の`{player}`はプレイヤー名に置き換えられます。**空にするとゲームの言語に応じたデフォルトのテキストを使用します**（例: 「Minecraft - A player joined」 / 「{player} joined the server.」） |
| `leaveTitle` / `leaveBody` | 「プレイヤーが退出した」通知のテキスト（`notifyOnLeave`が`true`の場合のみ使用）。空の場合はゲームの言語に応じたデフォルトのテキスト |
| `notifyOnLeave` | `true`にすると、プレイヤーの退出時にも通知します。デフォルトは`false`。プレイヤーリストから1秒未満だけ消えたプレイヤー（サーバーがリストを再構築した場合）は、退出したとはみなしません |
| `sound` | `true`（デフォルト）の場合、通知ごとに短いチャイムを再生します（参加時は上昇音、退出時は下降音） |
| `soundVolume` | チャイムの音量。`0`〜`100`（デフォルトは`40`） |
| `watchlistEnabled` | `true`（デフォルト）の場合、ウォッチリストを適用します。`false`の場合はウォッチリストを無視し、全員について通知します。登録内容は保持されます |
| `watchlist` | プレイヤー名（大文字・小文字を区別しない）またはUUID。**1件以上登録されている場合は、登録されたプレイヤーのみ通知します。** 空の場合は全員が対象です |
| `blocklistEnabled` | `true`（デフォルト）の場合、ブロックリストを適用します。`false`の場合はブロックリストを無視します。登録内容は保持されます |
| `blocklist` | **通知しない**プレイヤーの名前またはUUID。ブロックリストはウォッチリストより優先されます |
| `language` | Mod自体のテキストの言語。`"auto"`（デフォルト。ゲームの言語に従う）、`"en"`または`"ja"` |
| `onlyWhenUnfocused` | `false`（デフォルト）: Minecraftのウィンドウにフォーカスがある間も通知します。`true`: ウィンドウにフォーカスが**ない**間のみ通知します（例: 別のアプリを使用中、またはAlt+Tabで切り替えた状態）。`/joinnotify test`はこの設定を無視します |
| `icon` | 通知アイコン名（freedesktopのアイコン名）。**Linuxのみ** |
| `timeoutMillis` | 表示時間（ミリ秒）。`-1` = デスクトップのデフォルト、`0` = 自動的に閉じない。**Linuxのみ**（Windows / macOSではOSの設定に従う） |
| `initialSyncGraceTicks` | 接続直後の初期同期として扱う猶予期間（20ティック = 1秒） |
| `duplicateSuppressSeconds` | 同じプレイヤーを再通知しない秒数（タブリストの再構築時の二重通知を防止） |

**編集後は、ゲーム内で`/joinnotify reload`を実行するか、ゲームを再起動してください。** JSONが不正な場合、元のファイルは上書きされず、エラーがログに記録され、以前の設定が引き続き使用されます。

### アドレスの形式

アドレスは**マルチプレイ画面に入力するとおりに**登録してください（SRVレコードの解決前に、文字列として照合されます）。

- ポートを省略した場合は`25565`として扱われます: `example.com` ≡ `example.com:25565`
- 大文字・小文字、前後の空白、末尾のドットは区別されません
- ポートが異なる場合は**別のサーバー**として扱われます（`example.com:25566`は`example.com`に一致しません）
- サブドメインや部分一致には対応していません（`example.com`を登録しても`evil.example.com`は対象になりません）
- IPv6では角括弧を使用します。例: `[::1]:25565`（ポートなしの`[::1]`や、角括弧なしの`::1`も使用できます）。同じアドレスの異なる表記（`2001:db8::1`と`2001:0DB8:0:0:0:0:0:1`）は同一として扱われます
- 照合のためのDNS名前解決は行いません

### ゲーム内コマンド（クライアント側のみで処理され、サーバーには送信されません）

| コマンド | 説明 |
|---|---|
| `/joinnotify add` | 現在接続中のサーバーを登録 |
| `/joinnotify add <address>` | 指定したアドレスを登録 |
| `/joinnotify remove <address>` | 登録済みのアドレスを削除 |
| `/joinnotify list` | 登録済みサーバーの一覧を表示（正規化後の形式も表示） |
| `/joinnotify status` | 現在のサーバーと、通知が有効かどうかを表示 |
| `/joinnotify language` | 現在の言語設定を表示 |
| `/joinnotify language <auto\|en\|ja>` | 言語を変更（`auto`はゲームの言語に従う） |
| `/joinnotify settings` | 現在のすべての設定を表示 |
| `/joinnotify onlyWhenUnfocused` | フォーカスフィルターが`true`か`false`かを表示 |
| `/joinnotify onlyWhenUnfocused <true\|false>` | Minecraftのウィンドウにフォーカスがない間のみ通知 |
| `/joinnotify notifyOnLeave [true\|false]` | 退出通知の設定を表示 / 変更 |
| `/joinnotify sound [true\|false]` | 通知音の設定を表示 / 変更 |
| `/joinnotify soundVolume [0-100]` | 音量を表示 / 変更 |
| `/joinnotify enabled [true\|false]` | Modの通知設定を表示 / オン・オフ |
| `/joinnotify watchlist` | ウォッチリストを表示（有効かどうかも表示） |
| `/joinnotify watchlist enabled [true\|false]` | ウォッチリストの設定を表示 / オン・オフ（登録内容は保持） |
| `/joinnotify watchlist add <player>` / `remove <player>` | プレイヤーを追加 / 削除（名前またはUUID） |
| `/joinnotify blocklist` | ブロックリストを表示（有効かどうかも表示） |
| `/joinnotify blocklist enabled [true\|false]` | ブロックリストの設定を表示 / オン・オフ（登録内容は保持） |
| `/joinnotify blocklist add <player>` / `remove <player>` | プレイヤーを追加 / 削除（名前またはUUID） |
| `/joinnotify reload` | 設定ファイルを再読み込み |
| `/joinnotify test` | テスト通知を送信（通知が表示されるか確認） |

上記の各設定は、`/joinnotify settings <name> [value]`という形式でも指定できます。

これらのコマンドで変更した内容はすべて、**設定ファイルに直ちに、かつ永続的に保存されます**（再起動後も保持されます）。

### Mod Menu（任意）

[Mod Menu](https://modrinth.com/mod/modmenu)がインストールされている場合は、Mod Menuを開き、Player Join Notifierを選択して設定ボタンをクリックします。以下を変更できます。

- 通知のオン・オフ（`enabled`）
- ゲームにフォーカスがないときのみ通知（`onlyWhenUnfocused`）
- 言語（Auto / English / 日本語）
- 退出通知（`notifyOnLeave`）と通知音（`sound`）
- ウォッチリストとブロックリストのオン・オフ（`watchlistEnabled`、`blocklistEnabled`）
- 登録済みサーバーリスト、ウォッチリスト、ブロックリスト（追加・削除）

クリックするたびに変更が直ちに適用・保存されます。別途「保存」する必要はありません。Mod Menuは必須ではありません。使用しない場合は、コマンドを使うかJSONファイルを編集してください。

### ウォッチリスト、ブロックリスト、通知音の仕組み

- **ウォッチリスト**（「友達だけ」を対象にする場合）: 1件以上登録されている間は、そのプレイヤーのみ通知します。空の場合は全員が対象です。`/joinnotify watchlist add Steve`
- **ブロックリスト**: 登録されたプレイヤーは通知されません。両方のリストに登録されている場合は、ブロックリストが優先されます
- 登録するのはプレイヤー名（大文字・小文字を区別しない）またはUUIDです。名前はプレイヤーリストに表示される名前と照合されます
- 両方のリストは参加通知と退出通知に適用され、永続的に保存されます
- 各リストにはオン・オフの切り替え（`watchlistEnabled` / `blocklistEnabled`）があります。オフにするとリストは無視されますが、**登録内容は保持される**ため、後から再び有効にできます
- **通知音**: コード内で生成し、Java Soundで再生する短い2音のチャイムです（音声ファイルや追加ライブラリは不要）。そのためLinux、Windows、macOSで同じように動作します。通知と一緒に再生されるため、`onlyWhenUnfocused`や各リストによって通知が省略された場合は音も再生されません。OS独自の通知音も再生される場合があります。そちらだけを使用したい場合は、`/joinnotify sound false`でチャイムをオフにしてください

## 動作の仕組み（誤検知の防止）

Modはティックごとに、クライアントのプレイヤーリストに含まれる**UUIDの集合**を前回の集合と比較します（パケットを直接フックするMixinは使用しません）。

- **新規参加** = 前回の集合になかったUUIDが現れた場合。ping、表示名、ゲームモードなどの更新では集合は変わらないため、参加と誤認されることはありません
- **初期同期は除外**: プレイヤーリストの受信が始まってから`initialSyncGraceTicks`の期間（デフォルトは2秒）に現れたプレイヤーは、通知せずに全員「既知」として記録します。サーバーを切り替えたとき（プロキシ経由など）や再接続したときには、毎回基準を取り直します
- **重複を防止**: 既知のUUIDは通知しません。退出したUUIDは集合から削除されるため、再参加すると再び通知されます。タブリストが一時的に再構築された場合に備え、同じUUIDについては`duplicateSuppressSeconds`以内に再通知しません
- **フォーカスフィルター（任意）**: `onlyWhenUnfocused`を`true`にすると、ゲームウィンドウにフォーカスがある間の参加は通知しません（ゲーム内ですでに確認できるため）。全画面表示では、OSが通知をまったく表示しない場合があることに注意してください
- **自分自身については通知されません**（UUIDで確認）
- 通知は専用スレッドから送信されるため、ゲームのメインスレッドが待機することはありません。通知サービスへの接続失敗、認証エラー、タイムアウト（5秒）などの失敗はWARNとしてログに記録されるだけで（最大1分に1回）、ゲームには影響しません

## ビルド

必要なもの: **JDK 25**、**Gradle 9.6**（初回のwrapper生成にのみ使用）、インターネット接続（MinecraftとFabricの取得に必要）。

```bash
# 初回のみ: Gradle wrapperを生成（システムのgradleを使用）
gradle wrapper --gradle-version 9.6.0

./gradlew build          # → build/libs/player-join-notifier-1.2.0.jar
./gradlew runClient      # 動作確認用の開発クライアントを起動
```

> Mod Menuへの対応はコンパイル時のみです。Gradleは任意の設定画面をコンパイルするために、`maven.terraformersmc.com`から`com.terraformersmc:modmenu`を取得します。Mod MenuをインストールしなくてもModは正常に動作し、この依存関係はjarに同梱されません。
> このプロジェクトには`gradle-wrapper.jar`（バイナリ）は含まれていません。上記のように`gradle wrapper`で生成するか、Fabric公式のexample modから`gradlew`ファイルをコピーしてください。
> Minecraft 26.1以降は難読化されていないため、Loomは`net.fabricmc.fabric-loom`、依存関係には`implementation`を使用し、マッピングは指定しません。バージョンは`gradle.properties`で管理されています（推奨値: https://fabricmc.net/develop/）。

## テスト

MinecraftやGradleなしで実行できるセルフテストが含まれています（JDKのみ必要）。

```bash
bash tests/run-core-tests.sh            # アドレスの正規化、参加検出、通知テキスト、バスアドレスの解析、OS検出、macOSコマンド生成、翻訳（言語切り替え、キーの整合性）、退出検出、ウォッチリスト/ブロックリストの照合、通知チャイムの生成
bash tests/run-dbus-integration-test.sh # （Linuxのみ）実際のdbus-daemon上のモック通知サービスに本物のNotifyを送信
```

### 実機での手動確認

1. `./gradlew build`が成功する
2. jarを`mods`に入れて起動すると、ログに`Player Join Notifier initialized`と表示される
3. ゲーム内で`/joinnotify test`を実行する → OSの通知が表示される（Linux: deepin / KDE Plasma、およびWindowsとmacOS）
4. 対象サーバーに接続し、`/joinnotify add`を実行する。`/joinnotify status`で通知が有効と表示される
5. 別のアカウントで同じサーバーに参加する → 通知が**ちょうど1件**表示され、接続時にすでにオンラインだったプレイヤーについては通知されない
6. 別のアカウントが退出して再参加する → 再び通知が表示される
7. 未登録のサーバーでは通知が表示されない（`/joinnotify status`では無効と表示される）

## トラブルシューティング

### Windows

- **何も表示されない**: 「設定 → システム → 通知」で通知がオンになっており、集中モード / おやすみモードがオフになっていることを確認してください。Java（`javaw.exe` / Java(TM) Platform SE binary）の通知がオフになっていると、何も表示されません
- ログに`System tray notifications are unavailable here`と表示される場合は、`java.awt.headless=true`が設定されているか、環境がトレイに対応していません

### macOS

- **何も表示されない**: 通知は「スクリプトエディタ」という名前で表示されます。「システム設定 → 通知」でスクリプトエディタの通知を許可し、集中モードをオフにしてください

### Linux

- **`/joinnotify test`で何も表示されない**: ログのWARN行（`PlayerJoinNotifier`）を確認してください。`echo $DBUS_SESSION_BUS_ADDRESS`と`echo $XDG_RUNTIME_DIR`が空でないこと、およびランチャーがデスクトップセッションから起動されたことを確認してください。アドレスが見つからない場合は、`$XDG_RUNTIME_DIR/bus` → `/run/user/<uid>/bus`も試されます
- **通知デーモンの確認**: `busctl --user introspect org.freedesktop.Notifications /org/freedesktop/Notifications`でサービスの有無を確認できます
- **Flatpak版ランチャー**: サンドボックスによってD-Busへのアクセスが制限される場合があります。`org.freedesktop.Notifications`への通信権限を付与してください（`--talk-name=org.freedesktop.Notifications`）
- **`unix:abstract=`形式のバス**にはJavaから接続できないため、サポートされていません

## 既知の制限

- 対象は「マルチプレイ画面に入力したアドレス」で照合されます。SRVレコードが別のホストに解決される場合でも、入力したアドレスを登録してください
- シングルプレイとLANホストは対象外です
- Windows / macOSの通知はOS標準の仕組みを使用するため、見た目、表示時間、アイコンは変更できません
- Windowsではトースト通知の送信元として「Java」が表示される場合があります

## ライセンス

MIT — [LICENSE](LICENSE)を参照してください。
