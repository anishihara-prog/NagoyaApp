# NagoyaApp 開発環境・構成

名古屋市の行政・福祉サービスを、世帯の状況に応じて検索する Expo / React Native アプリです。Web とスマートフォン向けに共通の画面・データを使います。この文書はリポジトリ直下の NagoyaApp を対象とし、別リポジトリの `nagoya-fukushi-navi` は含みません。

## 別環境で始める

1. リポジトリを取得し、そのルートディレクトリに移動します。
2. Node.js と npm を用意します。GitHub Actions では Node.js 24 を使用しています。
3. ロックファイルに従って依存関係をインストールします。
4. Expo Web を起動し、表示された URL をブラウザで開きます。

```sh
npm ci
npx expo start --web --port 8081 --clear
```

`--clear` は Metro の古いキャッシュが表示される場合に有効です。スマートフォン向けの起動は `npm run android`、`npm run ios` または `npm start` を使用します。実機・エミュレータ等の準備は [Expo SDK 54 のドキュメント](https://docs.expo.dev/versions/v54.0.0/)を参照してください。

`git clone` で取得できるのはコミット済みの内容です。別環境へ未コミット変更を引き継ぐ場合は、必要な変更を安全に引き継いでください。`node_modules/`、`.expo/`、`dist/`、`.env` は Git 管理外です。

## ディレクトリ構成

```text
App.js                       エントリポイント、画面遷移の定義
app.json                     Expo のアプリ設定・プロジェクト情報
eas.json                     EAS Build の設定
package.json                 依存関係と npm コマンド
src/
  screens/                   入力・検索結果・詳細などの画面
  data/                      サービス、マッチ条件、区別情報
  components/                フィードバック、来場者数の共通 UI
  config/appsScript.js       Google Apps Script 接続先
  context/ServicesContext.js サービス一覧の Context
  theme.js                   色・余白などの共通スタイル
assets/                      画像・アイコン
public/index.html            Web の HTML テンプレート
gas/feedback.gs              フィードバック・来場者数用 Apps Script
scripts/                     マッチ条件の確認、E2E、データ出力など
.github/workflows/           リンク・掲載内容の変更チェック
```

`package.json` のエントリは Expo の `AppEntry.js` で、そこからルートの [App.js](./App.js) が読み込まれます。画面遷移には React Navigation のスタックを使用しており、Expo Router の `app/` ディレクトリは使用していません。

## 画面とデータの流れ

1. [ProfileScreen.js](./src/screens/ProfileScreen.js) で本人・家族の情報と困りごとを入力します。検索時に `profile` を組み立て、子どもの状況などから `concerns` と `sit` を補完します。本人が選んだ困りごとは `explicitConcerns` に保持します。
2. [ResultsScreen.js](./src/screens/ResultsScreen.js) がサービスの `cond(profile)`、年齢、明示的な困りごとなどで絞り込み、救急・防災・本人・家族別に分類します。「全件」表示もあります。
3. [DetailScreen.js](./src/screens/DetailScreen.js) がサービス ID から詳細、問い合わせ先、公式リンクを表示します。
4. [ChatScreen.js](./src/screens/ChatScreen.js) はプロフィールとサービス一覧を基に Gemini API へ質問を送信します。[DisasterScreen.js](./src/screens/DisasterScreen.js) は区別の防災情報を表示します。

通常の画面は [services.js](./src/data/services.js) の `SERVICES` を直接参照します。[ServicesContext.js](./src/context/ServicesContext.js) も同じ一覧を提供します。

## サービス項目の変更

- [services.js](./src/data/services.js): 一意の `id`、タイトル、分類 `cat`、対象 `target`、説明、URL、問い合わせ先、判定関数 `cond` などを定義します。
- [condFunctions.js](./src/data/condFunctions.js): Google Sheets から取得したデータに判定関数を付けるための ID 別マップです。対応する `cond` と整合させます。
- [matchConditionLabels.json](./src/data/matchConditionLabels.json): 詳細画面に表示する ID 別の日本語マッチ条件です。判定と整合させます。
- [ResultsScreen.js](./src/screens/ResultsScreen.js): 分類、年齢判定、困りごとによる絞り込み、家族別表示も結果に影響します。項目追加時はこれらも確認してください。
- [districts.js](./src/data/districts.js): 区の一覧と防災関連情報を定義します。

## 外部サービスと機密情報

- チャットは `EXPO_PUBLIC_GEMINI_API_KEY` を参照します。[.env.example](./.env.example) に記載された変数名とは一致していないため、そのままコピーしてもチャットの設定にはなりません。
- `EXPO_PUBLIC_` 変数はクライアントのバンドルに含まれ、閲覧者に見えるため秘密を保てません。API キーを含む `.env` はコミット・共有せず、公開時はサーバー側でキーを管理する構成にしてください。
- チャットは入力されたプロフィール等を外部 API に送信します。開発・確認には実在する個人情報を使用しないでください。
- [appsScript.js](./src/config/appsScript.js) は既存の Apps Script を参照します。ローカル実行でもフィードバック送信や来場者登録が接続先に影響します。別環境で独立して使う場合は [feedback.gs](./gas/feedback.gs) のデプロイと接続先を確認してください。

## 主なコマンド

```sh
npm run lint           # Expo ESLint
npm test               # マッチ条件の確認結果を出力（目視レビュー用）
npm run audit          # cond のパターン確認
npm run export:matrix  # マッチ結果の確認用データ出力
npm run export:fields  # 検索項目の確認用データ出力
```

`npm run test:e2e` は別途起動した Web サーバーに対して実行します。`playwright-core` と Chromium が必要で、`playwright-core` はこのプロジェクトの依存関係に含まれていません。詳細は [e2e-smoke.cjs](./scripts/e2e-smoke.cjs) を参照してください。

公開 Web 版の AI 相談は一時停止しています。ローカル開発版とは動作が異なります。公開用ビルドでは環境変数の読み込みとバンドルへの埋め込みを無効にしてください。

```sh
EXPO_NO_DOTENV=1 EXPO_NO_CLIENT_ENV_VARS=1 npx expo export --platform web --clear
```

公開先の Expo プロジェクトと生成物を確認し、機密情報を含むビルドを公開しないでください。AI 相談の再開には、サーバー側でのキー管理と不正利用対策が必要です。
