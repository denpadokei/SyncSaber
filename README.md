# SyncSaber

[![Build and Release](https://github.com/denpadokei/SyncSaber/actions/workflows/build-and-release.yml/badge.svg)](https://github.com/denpadokei/SyncSaber/actions/workflows/build-and-release.yml)

お気に入りマッパーの新曲や BeastSaber のフィード、ScoreSaber のランク譜面を自動で集めてくる MOD です。上流は rambo412/SyncSaber (オリジナルの作者は brian91292) で、現在はこのフォークで Beat Saber 1.47.0 向けにメンテナンスしています。

## 機能

- `FavoriteMappers.ini` に書いたマッパーの譜面を BeatSaver API から検索してダウンロードする
- BeastSaber の Followings / Bookmarks / Curator Recommended フィードを同期する
- ScoreSaber のランク譜面 (PP songs) を取得してダウンロードする
- MOD 読み込み時に 1 回同期し、その後 30 分ごとのタイマーで再同期する (DEBUG ビルドでは 30 秒)
- ダウンロード済みの譜面ハッシュを記録し、同じ譜面を二重に取得しない
- 取得した曲を `Playlists` フォルダのプレイリスト (SyncSaberPlaylist など) に自動で追加する
- 同期の進捗をゲーム内のフローティングスクリーンに表示する (約 5 秒で消える)
- PlaylistDownLoader が入っている場合は、通知テキストとプレイリストの曲チェックを連携する

## 動作環境

| 項目 | 内容 |
| --- | --- |
| Beat Saber | 1.47.0 |
| 依存 MOD | BSIPA 4.3.8 / SiraUtil 3.5.1 / BeatSaberMarkupLanguage 1.14.3 / BS Utils 1.14.4 / SongCore 3.17.0 |

## インストール

1. Beat Saber を 1.47.0 に合わせる (BSManager などのバージョン管理ツールを推奨)
2. BSIPA と上記の依存 MOD をインストールする
3. [Releases](https://github.com/denpadokei/SyncSaber/releases) から `SyncSaber-11.0.0-bs1.47.0.zip` をダウンロードし、`Plugins` フォルダをゲームフォルダへ上書きコピーする

## 使い方

1. 初回起動時に `UserData\FavoriteMappers.ini` が作成される。1 行に 1 人ずつ、BeatSaver のユーザー名を書く
2. ゲーム内の Settings にある「SYNC SABER」を開き、必要なら BeastSaber のユーザー名を入力する
3. 起動時の同期が終わると、以降は 30 分ごとに新しい曲を確認する
4. 曲の取得中にゲームプレイへ入ると処理は待機し、メニューに戻ると再開する
5. ダウンロード履歴は `UserData\SyncSaberHistory.txt`、生成されたプレイリストは `Playlists\*.json` に保存される

BeastSaber のフィード同期は、ユーザー名が空のままだと Followings / Bookmarks がスキップされます。Curator Recommended と PP songs はユーザー名が無くても動作します。

## 設定

ゲーム内 Settings の「SYNC SABER」から変更できます。値は BSIPA の生成設定として `UserData` フォルダ内の JSON に保存されます。

| 項目 | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| AutoDownloadSongs | bool | true | 見つけた曲を自動でダウンロードする。オフにするとプレイリストへの追加だけを行う |
| BeastSaberUsername | string | (空) | BeastSaber のユーザー名。空だと Followings / Bookmarks をスキップする |
| MaxFollowingsPages | int | 3 | Followings フィードを読む最大ページ数 (0 は無制限)。設定ファイルのみ |
| MaxBookmarksPages | int | 3 | Bookmarks フィードを読む最大ページ数 (0 は無制限)。設定ファイルのみ |
| MaxCuratorRecommendedPages | int | 3 | Curator Recommended フィードを読む最大ページ数 (0 は無制限)。設定ファイルのみ |
| MaxPPSongsCount | int | 500 | 取得するランク譜面の最大数。設定ファイルのみ |
| RankSort | RankSort | LatestRankedAt | ランク譜面の並び順。UI では DateRanked / Difficurity として選べる |
| DeleteOldVersions | bool | false | 更新時に古いバージョンのフォルダを削除する |
| SyncBookmarksFeed | bool | true | BeastSaber の Bookmarks フィードを同期する |
| SyncCuratorRecommendedFeed | bool | false | BeastSaber の Curator Recommended フィードを同期する |
| SyncFollowingsFeed | bool | true | BeastSaber の Followings フィードを同期する |
| SyncPPSongs | bool | true | ScoreSaber のランク譜面を同期する |

## ビルド

```powershell
git clone https://github.com/denpadokei/SyncSaber.git
cd SyncSaber
dotnet build .\SyncSaber\SyncSaber.csproj -c Release
```

`BeatSaberDir` に Beat Saber のインストール先を設定すると、ゲームの参照アセンブリを解決できます。csproj の既定値は `SyncSaber\Refs` なので、ローカルではそのフォルダに参照 DLL を置くか `-p:BeatSaberDir=...` で上書きしてください。

GitHub Actions の `build-and-release.yml` が push ごとにビルドし、`X.X.X` 形式のタグを push するとリリースを作成します。

## ライセンス

MIT License (Copyright (c) 2019 brian91292)。上流の [rambo412/SyncSaber](https://github.com/rambo412/SyncSaber) と、オリジナルの作者 brian91292 に感謝します。
