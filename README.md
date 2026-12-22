# Futami Anko — Visual Brand Repository

二見杏胡（Futami Anko）のビジュアル設定、画像生成ルール、投稿方針、参照画像、制作履歴を管理するリポジトリです。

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
- [REFERENCE_INDEX](assets/reference/REFERENCE_INDEX.md)
- [Reference manifest](assets/reference/reference_manifest.json)

## Image upload
Binary WebP assets use the verified Git Data API + chunked Files Library transfer procedure:
- [IMAGE_UPLOAD_WORKFLOW](docs/IMAGE_UPLOAD_WORKFLOW.md)
- [stage-webp-upload.mjs](scripts/stage-webp-upload.mjs)

## Directory
- `specs/`: character, visual, brand, and generation rules
- `assets/reference/standard/`: standard Anko references
- `assets/reference/chibi/`: chibi Anko references
- `assets/reference/special-costume/`: special costume references
- `prompts/`: reusable prompts
- `gallery/`: accepted generated images
- `history/`: generation log and change history
- `schedule/`: production schedule settings

## Operation status
Initial references and upload procedure are registered. Scheduled image generation remains in validation until a repeatable generation and storage run is confirmed.
