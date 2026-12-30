# WoodStream Pinger

C#、.NET 10、および WinUI 3 (Windows App SDK) で構築された、複数ホストへの並行 Ping 実行・リアルタイム統計可視化 GUI ツールです。

![WoodStream Pinger](Assets/Square150x150Logo.scale-200.png)

---

## 主な機能

1. **複数ホストへの並行 Ping 実行**
   - 複数のホスト名または IP アドレスを一括登録（改行・カンマ区切り対応）
   - 全ホスト一括開始 / 一括停止
   - ホストごとの個別開始 / 個別停止 / 統計リセット / 削除
   - UI スレッドをブロックしない完全非同期・並行ループ処理 (`async/await`, `Task.Run`)

2. **Ping 各種パラメータの動的変更 (Expander)**
   - タイムアウト時間 (ms)
   - 送信インターバル (ms)
   - パケットバッファサイズ (1〜65500 Bytes)
   - 生存可能時間 (TTL: 1〜255)
   - フラグメント禁止 (Don't Fragment)
   - 試行回数 (0 = 手動停止までの継続ループ)

3. **リアルタイム統計・可視化**
   - 各ホストの最新ステータス（OK / Timeout / Unreachable / Error）バッジ表示
   - 最新応答時間 (Last RTT)
   - 送信パケット数 (Sent)、受信パケット数 (Received)、損失数・損失率 (Lost / Loss %)
   - 最小応答時間 (Min RTT)、最大応答時間 (Max RTT)、平均応答時間 (Avg RTT)
   - 下部ステータスバーによる全体サマリー集計（稼働数、総送信、総損失率、全体平均RTT）

4. **Ping 状況のドーナツ円グラフ表示**
   - ツールバーの「グラフ」ボタンで、右側パネルの表示 / 非表示をワンクリックで切り替え可能
   - 「全体」および一覧で選択した「選択中のホスト」の Ping 成功 (OK) / 失敗 (NG) の割合と件数をドーナツ円グラフでリアルタイム可視化

5. **実行結果出力 (CSV)（統計結果のエクスポート）**
   - ツールバーの「実行結果出力 (CSV)」ボタンから、全ホストの統計サマリーを CSV ファイルとして保存
   - Excel で直接開いた際の文字化けを防ぐ BOM 付き UTF-8 形式

6. **Ping 実行ログの CSV 記録**
   - Ping を 1 回実行するごとに `実行時間,宛先,応答時間(ms),TTL` を 1 行として日別 CSV ファイル（`WoodStreamPinger_Log_yyyyMMdd.csv`、BOM 付き UTF-8）へ自動追記
   - 設定メニューおよびパラメータ欄からログ記録の ON/OFF、保存先フォルダの変更（既定: `ドキュメント\WoodStreamPinger\Logs`）、保存先フォルダを開く操作が可能
   - ログ記録が有効な間は下部ステータスバーに「ログ記録中」バッジを表示

7. **テーマ対応 (ライト / ダークモード)**
   - Windows OS のシステムテーマ設定変更を自動検知して連動
   - アプリ内から「システムに従う」「ライト」「ダーク」を手動即時切り替え可能

8. **多言語対応 (日本語 / 英語)**
   - Windows の表示言語モード（UI Culture）を自動検知して初期選択
   - アプリ内から「自動」「日本語」「英語」を即時切り替え可能

9. **状態の自動復元**
   - 終了時のウィンドウ位置、サイズ、最大化状態を次回起動時に正確に復元
   - 登録ホストリスト、Ping パラメータ、ログ記録設定を `AppData\Local\WoodStreamPinger\settings.json` に安全に永続化

---

## 開発環境・必要要件

- **OS**: Windows 10 (バージョン 1809 / ビルド 17763) 以降、Windows 11
- **ランタイム**: .NET 10 SDK (`10.0.x`)
- **Windows App SDK**: 2.4.x (WinUI 3)
- **MVVM**: CommunityToolkit.Mvvm 8.4.x

---

## ビルド手順

### 開発用ビルド & デバッグ実行
```powershell
# プロジェクトのビルド
dotnet build

# アプリケーションの起動
dotnet run
```

### スタンドアロンインストーラ (.exe) の作成
実行環境アーキテクチャ（`x64`、`arm64`、または両方 `all`）に合わせた自己完結型（Self-Contained）のインストーラを作成します。
```powershell
# x64 と arm64 の両方を作成
powershell -ExecutionPolicy Bypass -File .\build-installer.ps1 -Architecture all

# 特定アーキテクチャのみ作成 (x64 または arm64)
powershell -ExecutionPolicy Bypass -File .\build-installer.ps1 -Architecture x64
```
生成されたインストーラは `.\Installer` フォルダに出力されます（例: `WoodStreamPinger_Setup_v1.0.1.1_x64.exe`、`WoodStreamPinger_Setup_v1.0.1.1_arm64.exe`）。

### winget への公開手順

1. 公開するコミットから x64 と arm64 のインストーラを作成し、GitHub Releases に同じバージョンの両ファイルを添付して公開します。公開後はファイルを差し替えないでください。
2. クリーンなテスト環境で、各アーキテクチャのインストール、サイレントインストール（Inno Setup の `/VERYSILENT`）、起動、アップグレード、アンインストールを確認します。
3. [WinGet-Create](https://github.com/microsoft/winget-create) をインストールし、公開した両インストーラの直接ダウンロード URL を渡してマニフェストを作成します。

   ```powershell
   winget install wingetcreate
   wingetcreate new "<公開した x64 インストーラの URL>" "<公開した arm64 インストーラの URL>"
   ```

4. 対話画面でパッケージ ID（例: `WoodStream.WoodStreamPinger`）、バージョン、発行元（`WoodStream Project`）、名前（`WoodStreamPinger`）、ライセンス（`MIT`）、説明を確認します。インストーラー形式は `inno` とし、各 URL のアーキテクチャと SHA256 が公開ファイルと一致することを確認します。生成時の PR 提出は、ローカル検証前には選択しないでください。
5. 生成されたマニフェストのディレクトリに対して `winget validate "<マニフェストのディレクトリ>"` を実行し、[Windows Sandbox でインストールを検証](https://learn.microsoft.com/windows/package-manager/package/repository#step-2-test-your-manifest-with-windows-sandbox)します。
6. [提出手順](https://learn.microsoft.com/windows/package-manager/package/repository)に従い、マニフェストを `microsoft/winget-pkgs` に PR として提出します。審査・マージ後に winget カタログへ反映されます。公開 URL や SHA256 が確定するまでマニフェストは作成できません。

### Microsoft Store 提出用パッケージの作成 (x64)

通常のビルドや EXE インストーラの設定を変えずに、Store 提出用の MSIX を作成できます。

```powershell
dotnet build .\WoodStreamPinger.csproj -c Release -r win-x64 `
  -p:Platform=x64 -p:WindowsPackageType=MSIX -p:GenerateAppxPackageOnBuild=true `
  -p:UapAppxPackageBuildMode=StoreUpload -p:AppxBundle=Never `
  -p:AppxPackageSigningEnabled=false -p:AppxSymbolPackageEnabled=false -p:SelfContained=true
```

`.\AppPackages` に生成された `.msixupload` を [Partner Center](https://partner.microsoft.com/dashboard) の対象アプリの **Packages** にアップロードします。Store が配布時に署名します。このコマンドで作成するパッケージにはクラッシュ解析用のシンボルは含まれません。

更新版を提出する際は `Package.appxmanifest` のパッケージバージョンを引き上げ、4 番目の値は `0` のままにします。提出前に、別途テスト用に署名した Release パッケージで、クリーンな Windows 環境での起動と主要機能を確認してください。

---

## ライセンス

本ソフトウェアは MIT ライセンスのもとで公開されています。詳細は [LICENSE](LICENSE) をご覧ください。
同梱しているサードパーティ製ライブラリのライセンス表記については [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) をご覧ください。
