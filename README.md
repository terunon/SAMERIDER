# SAMERIDER 開発・配布

## Windows版

既存のWindows向け発行は `scripts/publish-windows.ps1` を使用します。Windows版は従来のJSON＋`SAMERIDER_Import`画像フォルダー形式と、画像同梱の`.samerider`プロジェクトbundleの両方を読み書きできます。

## ブラウザ版（WebAssembly）

ブラウザ版はサーバー側へ画像をアップロードせず、PNG/GIFの読込とPNGの編集・出力をブラウザ内で行います。GIFの連番PNG取込、非破壊の全体サイズ変更・選択セルの色調変更、セル中心を基準とした1°刻みの回転、Undo/Redoに対応しています。右カラムの十字・回転ボタンは0.75秒長押しで連続入力できます。Web版では`.samerider`を読み書きできます。Windows版の旧JSONをWeb版で開く場合は、JSONを選んだ後、表示される画像ごとの選択ダイアログで対応するPNGを選んでください。プロジェクト内に同名PNGがある場合も、ダイアログに表示される参照先パスを確認して個別に割り当てます。画像は個別128MiB、合計512MiBまでです。

### 発行

初回のみ.NET 8向けWebAssembly workloadを導入し、Release発行します。

```sh
dotnet workload install wasm-tools-net8
dotnet publish developer/src/SAMERIDER.Browser/SAMERIDER.Browser.csproj -c Release
```

GitHub Pagesでは `.github/workflows/pages.yml` が `main` へのpush時にWeb版をビルド・公開します。初回はGitHubリポジトリの **Settings → Pages → Build and deployment → Source** を **GitHub Actions** に設定してください。公開対象は発行された `wwwroot` のみです。

発行後、次のディレクトリの内容を静的ホスティングへ配置します（SDKによって出力先が異なります）。

- `developer/src/SAMERIDER.Browser/bin/SAMERIDER.Browser/Release/net8.0-browser/publish/wwwroot`
- 旧SDKの場合: `developer/src/SAMERIDER.Browser/bin/SAMERIDER.Browser/Release/net8.0-browser/browser-wasm/AppBundle`

### ローカル確認

発行ディレクトリをHTTPサーバーで配信してブラウザから開きます。例:

```sh
cd developer/src/SAMERIDER.Browser/bin/SAMERIDER.Browser/Release/net8.0-browser/publish/wwwroot
python3 -m http.server 8000
```

`http://localhost:8000`を開いてください。ホスティング側は`.wasm`を`application/wasm`のContent-Typeで配信する必要があります。

`.samerider`はZIPベースの自己完結bundle形式です。ローカル配布・保存に対応しており、外部サーバーへの保存や同期は行いません。
