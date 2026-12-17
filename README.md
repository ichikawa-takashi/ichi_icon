# いっちー＆かわっち キャラクター素材管理

イラストを資料・SNS・提案書等に再利用するための独立透過PNG素材ライブラリです。リファレンスは参照専用、素材は別ファイルとして管理します。

**登録素材：全50点**

| 種類 | 点数 | 素材フォルダ |
|---|---:|---|
| いっちー単独 | 12 | [assets/icchy/](assets/icchy/) |
| かわっち単独 | 13 | [assets/kawacchi/](assets/kawacchi/) |
| コラボ | 13 | [assets/duo/](assets/duo/) |
| ミニアイコン | 6 | [assets/mini/](assets/mini/) |
| モチーフ | 6 | [assets/motifs/](assets/motifs/) |

## 最初に確認するファイル
- [ASSET_CATALOG.md](ASSET_CATALOG.md)：画像付き素材カタログ。
- [assets/manifest.csv](assets/manifest.csv)：ポーズ・サイズ・透過・版管理・SHA-256の台帳。
- [AGENTS.md](AGENTS.md)：AIが資料を作る際の必須ルール。
- [reference/character_reference_v4.pdf](reference/character_reference_v4.pdf)：造形・ポーズ参照専用。
- [prompts/reference_expansion.md](prompts/reference_expansion.md)：追加素材ごとの生成指示。

## 資料に使う方法
AIに「このリポジトリのAGENTS.mdと素材カタログを読み、用途に合う独立したPNG原本を使用。適切な素材がない場合だけ新規生成してください」と伝えます。デザイン見本やPDFからの切り抜き・画像抽出は禁止です。全身・胸上・アイコンの素材を目的に応じて選び、原寸を維持したまま縦横比を保って配置してください。

追加素材は既存のファイルを上書きせず、版付きの新しいPNGを登録し、台帳とカタログを更新してください。approvedは技術・目視確認済みを示し、ユーザーの正式なブランド承認とは別です。自動更新は設定していません。
