# WordPress AIリライト自動化 with n8n

WordPress の既存公開記事を対象に、`n8n`・`Brave Search API`・`Claude API`・`WordPress REST API` を連携させて、古い記事を自動で読みやすくリライトし、最新情報を反映したうえで再公開するワークフローです。

単なる API 接続ではなく、実運用で起きやすい詰まりどころまで潰し込みながら組み上げた構成になっています。

## このリポジトリで伝わること

- `n8n` を使った実務向けワークフロー設計力
- WordPress REST API を使った取得・更新の自動化
- Brave Search を使った最新情報の取り込み
- Claude を使った既存記事の自然なリライト設計
- 失敗時の分岐や継続実行を考慮した運用設計
- レンタルサーバー環境を含む実運用トラブルの切り分け力

## ワークフロー概要

処理フロー:

1. `Schedule Trigger` で毎日 AM3:00 に起動
2. WordPress REST API から公開記事を古い順で 1 件取得
3. 記事タイトルと現在年から検索クエリを生成
4. Brave Search API で関連記事・最新情報を取得
5. Claude API で本文をリライトし、古い情報を更新
6. WordPress REST API で記事を即時更新
7. `Static Data` に処理済み件数を記録

## 主な工夫

### 1. 1記事ずつ安全に進める設計
`Static Data` の `processed_count` を使って、毎回 1 件ずつ順番に処理する構成です。大量更新ではなく、品質を保ちながら着実に進める前提で設計しています。

### 2. Brave Search を使った情報補強
単純な言い換えではなく、外部検索結果をプロンプトに含めることで、古い情報を新しい内容に置き換えやすくしています。

### 3. HTML構造を維持したリライト
WordPress 本文をそのまま渡し、`h2` / `h3` などの構造をなるべく保持したまま、読みやすさ改善と最新化を両立するプロンプトにしています。

### 4. 失敗しても止まりにくいフロー
各ノードを `continueOnFail: true` に寄せつつ、`IF` と `No Op` を使って、記事未取得・リライト失敗・更新失敗時に安全に分岐できるようにしています。

## 実運用で解決したポイント

このワークフローは、設計だけでなく実際の接続・実行確認まで行い、以下のような現場寄りの課題を解消しています。

- `ConoHa WING` の海外アクセス制限で `REST-API` が 403 になる問題
- `Brave Search API` で `search_lang=ja` ではなく `jp` が必要な点
- `Accept: application/json` を明示しないと 422 になる点
- `n8n IF` ノードで数値や真偽値の型により分岐がずれる問題
- 公開記事取得は認証不要、更新時のみ Basic 認証が必要な切り分け

## リポジトリ構成

```text
wordpress-ai-rewrite-stable.json
README.md
```

## ワークフローファイル

- [`wordpress-ai-rewrite-stable.json`](./wordpress-ai-rewrite-stable.json)

`n8n` の `Import from JSON` からそのまま読み込める形式です。

## 利用技術

- `n8n`
- `WordPress REST API`
- `Anthropic Claude API`
- `Brave Search API`
- `JavaScript`

## セットアップ時の注意

公開用ファイルのため、認証情報は `env` 参照の形で残しています。
実際に動かすときは、環境に応じて固定値または適切な credential 管理へ置き換えてください。

例:

- `WP_BASIC_AUTH`
- `BRAVE_API_KEY`
- `ANTHROPIC_API_KEY`

また、サーバー側で REST API へのアクセス制限が有効だと、`n8n` から 403 になることがあります。特に `ConoHa WING` では `海外アクセス制限 > REST-API` の設定確認が重要です。

## アピールポイント

このワークフローは、AIを使った文章生成だけではなく、既存資産の保守運用を自動化している点が特徴です。

- 既存コンテンツの価値を維持・改善する発想
- API 連携だけでなく運用まで含めた設計
- 実行失敗やサーバー制限を前提にした堅牢化
- ノーコード基盤でも業務レベルまで設計を持っていけることの証明

## License

Portfolio / demonstration purpose.
