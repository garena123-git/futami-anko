# Futami Anko — Visual Reference & Generation Manual

二見杏胡（Futami Anko）のキャラクター設定、ビジュアルガイド、生成ルール、投稿方針、承認済み参照画像を管理するリポジトリです。

## 運用方針
- Xでは会話型キャラクター運用ではなく、画像作品の継続投稿を中心とする。
- キャラクターの同一性とブランド記号を守りながら、衣装・髪型・場面・構図を実験する。
- **生成した新作画像はChatGPTのスケジュール実行スレッド内に表示する。新作画像をGitへアップロード・保管しない。**
- Gitにはキャラクター設定、生成マニュアル、承認済み参照画像と、直近14日分の構図・ポーズメタデータを残す。
- 旧コンセプト「目が合っちゃった」は現行の投稿コンセプトとして使用しない。

## 正本
- [ANKO_CHARACTER_BIBLE](specs/ANKO_CHARACTER_BIBLE.md) — 全体像を把握するための統合設定書
- [MASTER_PROFILE](specs/MASTER_PROFILE.md)
- [VISUAL_GUIDE](specs/VISUAL_GUIDE.md)
- [BRAND_GUIDE](specs/BRAND_GUIDE.md)
- [GENERATION_RULES](specs/GENERATION_RULES.md)
- [CONTENT_STRATEGY](specs/CONTENT_STRATEGY.md)
- [EXPRESSION_ACTIVITY_DIVERSITY_GUIDE](specs/EXPRESSION_ACTIVITY_DIVERSITY_GUIDE.md) — 季節感・表情・視線・行動・環境・カメラの多様性
- [REFERENCE_INDEX](assets/reference/REFERENCE_INDEX.md)
- [Reference manifest](assets/reference/reference_manifest.json)
- [Composition history](schedule/composition_history.json) — 直近14日分の構図・ポーズメタデータ
- [Thread lifecycle](docs/THREAD_LIFECYCLE.md) — 制作スレッドの継続・引き継ぎ・自動化接続ルール

## 参照画像の分類
- `assets/reference/standard/`: 通常杏胡ちゃん（6枚）
- `assets/reference/chibi/`: デフォルメ杏胡ちゃん（3枚）
- `assets/reference/special-costume/`: 死神コスプレ（1枚）
- 参照画像の番号・用途・SHAはReference Index/manifestを参照。通常生成にデフォルメ・死神衣装の参照を混ぜない。

## Image upload manual
Git上の参照画像を追加・更新する場合のみ、次の検証済み手順を使用します。
- [IMAGE_UPLOAD_WORKFLOW](docs/IMAGE_UPLOAD_WORKFLOW.md)
- [stage-webp-upload.mjs](scripts/stage-webp-upload.mjs)

日々の生成物はGitへ登録しません。

## 制作スレッド運用
[THREAD_LIFECYCLE](docs/THREAD_LIFECYCLE.md) に従い、同日の5スロットは同一スレッドで完結させます。3日目のSlot 5を最初の移行判断点とし、通常は3〜5日を目安に引き継ぎます。新スレッド作成と既存スケジュールの接続先変更は別作業として扱い、接続先を確認するまで自動で移行したとみなしません。

## 運用設定
[schedule/production_plan.json](schedule/production_plan.json) — 06:30 JST、1回5枚、縦長9:16、Standard Ankoが既定。構図履歴は14日分を管理し、出力先はChatGPTスレッドです。
