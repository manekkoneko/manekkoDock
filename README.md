# manekkoDock

どこにでも置ける、タブ式のフローティングドック for Mac。
懐かしの DragThing のようなランチャーを、現代の macOS で使いたくて作りました。

<p align="center"><img src="images/application-dock.png" width="540" alt="Application タブのドック"></p>

![デスクトップに配置した複数のドック](images/desktop-expanded.png)

## 特徴

- **複数のドックを画面の好きな場所に**：タブで切り替えるフローティングドックをいくつでも置けます。画面端に隠れるポップアップ式にもできます
- **自由配置のグリッド**：アイテムはマス目に自由に配置でき、空きマスは空きマスのまま。ドラッグで並べ替え・入れ替え
- **見た目を細かくカスタマイズ**：タブの形（フォルダ／スクエア／ピル）、タイルの表現（フラット／ライン／ベベル／ベベル＋グラデーション／くぼみ／くぼみ＋グラデーション／ガラス）、色はカラーセット（6 セット・全 72 配色＋自作セット）から。タブごとに背景画像も貼れます
- **アイテムごとにカスタムアイコンと名前**：ドラッグした時に差し替わるアイコンも登録できます。元のファイルには一切触りません
- **スクリプトを「実行」できる**：未コンパイルの AppleScript ファイルを、エディタで開くのではなくそのまま実行できます（JXA も可）
- **Finder との連携**：アプリのタイルにファイルを落とすとそのアプリで開き、フォルダのタイルに落とすと中へ移動。ゴミ箱アイテム（落とすとゴミ箱へ、ボリュームは取り出し）と、マウント中のディスクが並ぶディスクドックもあります
- **誤操作防止**：ドックのロック（⌘L）、アプリごとに「最前面にする」ルール、背面で自動で最小化／前面で自動で復帰
- **ワークスペース**：ドックの配置と設定を丸ごと保存して、仕事用・趣味用など切り替えられます
- **URL タイル**：Web サイトをタイルとして登録でき、サイトのタイトルとアイコンを自動で取得します
- **自動アップデート**：Sparkle による更新確認に対応しています
- **表示言語の切り替え**：日本語／English を設定から切り替えられます（初期値は Mac の言語に自動で合わせます）

## スクリーンショット

<p align="center"><img src="images/folder-dock.png" width="250" alt="カスタムアイコンと色を付けたフォルダドック"> <img src="images/url-dock.png" width="500" alt="URL タイルを並べたドック"></p>

<img src="images/item-settings-ja.png" width="49%" alt="アイテム設定画面"> <img src="images/trash-menu.png" width="49%" alt="ゴミ箱アイテムの右クリックメニュー">

## 動作環境

- **macOS 13 以降**（動作確認は macOS 26 のみです）
- **Apple Silicon のみ**（Intel Mac には対応していません。検証できる環境がないためです）

## インストール

1. [Releases](https://github.com/manekkoneko/manekkoDock/releases) から最新の `manekkoDock.dmg` をダウンロード
2. DMG を開き、manekkoDock を「アプリケーション」フォルダへドラッグ
3. 初回起動だけ、下の手順が必要です

### 初回起動の手順（大事）

manekkoDock は Apple の開発者署名・公証を受けていないため、初回起動時に「Apple は manekkoDock が Mac に危害を加える可能性のあるマルウェアを含んでいないことを確認できませんでした」と表示されます。これは署名がないアプリ全般に出る警告です。

1. manekkoDock をダブルクリックし、警告が出たら「完了」を押す（「ゴミ箱に入れる」は押さない）
2. 「システム設定」→「プライバシーとセキュリティ」を開く
3. 下の「セキュリティ」欄に「manekkoDock はブロックされました」と出ているので、「このまま開く」を押す
4. パスワード／Touch ID で認証し、確認ダイアログで「開く」を押す

一度許可すれば、次回からは普通にダブルクリックで開けます。

## プライバシー

manekkoDock は利用データを収集しません。ネットワーク通信は、アップデートの確認・ダウンロードと、URL タイルを追加したときにそのサイトのタイトルとアイコンを取得する場合に限ります。設定はあなたの Mac の中（`~/Library/Application Support/manekkoDock/`）にだけ保存されます。

## 既知の制限

- Intel Mac では動作しません（Apple Silicon のみ）
- マルチモニター環境は未検証です
- Mission Control のデスクトップ（スペース）では、ドックは「常に最前面」設定と「最前面にするアプリ」のルールに従って表示されます。デスクトップごとにドックを割り当てる機能はありません

## サポート・連絡先

不具合の報告や要望は [Issues](https://github.com/manekkoneko/manekkoDock/issues) へお願いします。個人で開発しているため、お返事や対応にお時間をいただくことがあります。

## 応援について

manekkoDock は無料です。気に入っていただけたら、[Ko-fi](https://ko-fi.com/manekkoneko) での応援（投げ銭）を歓迎します。

## ライセンス

フリーウェアです。ソースコードは公開していません。

---

# manekkoDock (English)

A tabbed floating dock for Mac that you can place anywhere on screen — a launcher in the spirit of the classic DragThing, built for modern macOS.

<p align="center"><img src="images/application-dock.png" width="540" alt="A dock on the Application tab"></p>

![Multiple docks placed on the desktop](images/desktop-expanded.png)

## Features

- **Multiple docks, anywhere**: Create as many tabbed floating docks as you like; they can also hide at the screen edge and pop out on hover
- **Free-placement grid**: Place items freely on a grid — empty cells stay empty. Drag to rearrange and swap
- **Deep visual customization**: Tab shapes (folder / square / pill), tile styles (flat, line, bevel, bevel+gradient, inset, inset+gradient, glass), colour sets (72 colour schemes in 6 sets, plus your own), and per-tab background images
- **Per-item custom icons and names**, including an alternate icon shown while dragging over a tile. Original files are never modified
- **Runs scripts instead of opening them**: Uncompiled AppleScript files run directly (JXA supported too)
- **Finder integration**: Drop files on an app tile to open them in that app, or on a folder tile to move them in. Includes a Trash item (volumes are ejected instead) and a Disk Dock that lists mounted volumes
- **Safety touches**: Dock lock (⌘L), per-app "bring to front" rules, auto-minimize when in the background and auto-restore when in front
- **Workspaces**: Save the whole layout and settings as a set and switch between them (work, hobby, games…)
- **URL tiles**: Register websites as tiles, with the site title and icon fetched automatically
- **Automatic updates**: Update checks powered by Sparkle
- **UI language**: Switch between Japanese and English in settings (defaults to your Mac's language)

## Screenshots

<p align="center"><img src="images/folder-dock.png" width="250" alt="A folder dock with custom icons and colours"> <img src="images/url-dock.png" width="500" alt="A dock of URL tiles"></p>

<img src="images/item-settings-ja.png" width="49%" alt="Item settings (Japanese UI)"> <img src="images/trash-menu.png" width="49%" alt="Trash item context menu">

## Requirements

- **macOS 13 or later** (tested only on macOS 26)
- **Apple Silicon only** (Intel Macs are not supported — there is no Intel machine available for testing)

## Installation

1. Download the latest `manekkoDock.dmg` from [Releases](https://github.com/manekkoneko/manekkoDock/releases)
2. Open the DMG and drag manekkoDock into your Applications folder
3. First launch only: follow the steps below

### First launch (important)

manekkoDock is not signed or notarized with Apple, so on first launch macOS will say it "could not verify manekkoDock is free of malware". This warning appears for any unsigned app.

1. Double-click manekkoDock, then click **Done** in the warning (do **not** click "Move to Trash")
2. Open **System Settings → Privacy & Security**
3. In the **Security** section, next to "manekkoDock was blocked…", click **Open Anyway**
4. Authenticate, then click **Open** in the confirmation dialog

After this one-time approval, it opens with a normal double-click.

## Privacy

manekkoDock collects no usage data. It connects to the network only to check for and download updates, and to fetch a site's title and icon when you add a URL tile. Your settings are stored only on your Mac (`~/Library/Application Support/manekkoDock/`).

## Known limitations

- Apple Silicon only; Intel Macs are not supported
- Multi-monitor setups are untested
- On Mission Control desktops (Spaces), docks follow the "always on top" setting and per-app front rules; there is no per-desktop dock assignment

## Support

Please report bugs and requests via [Issues](https://github.com/manekkoneko/manekkoDock/issues). This is a solo project, so replies may take a while.

## Support the project

manekkoDock is free. If you enjoy it, tips via [Ko-fi](https://ko-fi.com/manekkoneko) are very welcome.

## License

Freeware. The source code is not published.
