# Futami Anko — Visual Brand Repository

二見杏胡（Futami Anko）のビジュアル設定、画像生成ルール、投稿方針、制作履歴を管理するリポジトリです。

## 方針
- Xでは会話型キャラクター運用ではなく、画像作品の継続投稿を中心とする。
- キャラクターの同一性とブランド記号を守りながら、衣装・髪型・場面・構図を実験する。
- 生成画像は採用判定後に `gallery/` へ登録し、制作情報を履歴に残す。
- 旧コンセプト「目が合っちゃった」は現行の投稿コンセプトとして使用しない。

## 正本
- [MASTER_PROFILE](specs/MASTER_PROFILE.md)
- [VISUAL_GUIDE](specs/VISUAL_GUIDE.md)
- [BRAND_GUIDE](specs/BRAND_GUIDE.md)
- [GENERATION_RULES](specs/GENERATION_RULES.md)
- [CONTENT_STRATEGY](specs/CONTENT_STRATEGY.md)

## ディレクトリ
- `specs/`: キャラクター・ブランド・生成仕様
- `assets/reference/`: 承認済み参照画像
- `prompts/`: 再利用プロンプト
- `gallery/`: 採用画像
- `history/`: 生成ログと変更履歴
- `schedule/`: 制作スケジュール設定

## 運用ステータス
初期仕様整備中。自動生成スケジュールは、参照画像と生成・保存経路を検証してから有効化します。
