# CLAUDE.md — bioskilldx.github.io

`~/works/Claude/CLAUDE.md` の規約と `~/works/Claude/BioSkillDX/CLAUDE.md` の事業文脈を継承する。本リポジトリは **BioSkillDX プロジェクト公式サイト**（GitHub Pages）。

## 役割

- **公開 URL**: <https://bioskilldx.github.io/>
- **リポジトリ**: `BioSkillDX/bioskilldx.github.io`（public）
- **目的**: BioSkill-Legacy プロジェクトの広報・イベント告知・ニュース配信
- **ホスティング**: GitHub Pages（`.nojekyll` で Jekyll 無効化、素の HTML/CSS/JS を配信）
- **ビルドツールなし**: 素のファイルをそのまま配信。ただしニュース・イベントの詳細ページ（`news/<id>.html`, `events/<id>.html`）と `sitemap.xml` は `node tools/generate-detail-pages.mjs` で生成してコミットする
- **反映**: ブランチ → PR → main にマージした時点で本番公開（main への直接 push はしない）

## 言語ポリシー（重要 — 親規約より厳格）

公開リポジトリのため、コミット・PR・issue 関連の文章は英語:

- README / コミットメッセージ / PR タイトル・説明 / issue → **英語**
- HTML 本文の表示テキスト・ニュース・イベント紹介は **日本語 + 英語併記**。UI の固定文言は `js/translations.js`、ニュース・イベント本文は `data/*.js` の `{ ja, en }` で管理
- ソース内コメント（HTML/CSS/JS）は短く、英語推奨（複雑な意図を残す箇所のみ。日本語可だが他者が読む前提で抑制的に）

## 技術スタック

- **Vanilla HTML/CSS/JS**（フレームワーク不使用、親規約準拠）
- CSS: `css/style.css` 1 ファイル集約
- JS: `js/` 配下（`main.js`, `events.js`, `news.js`, `translations.js`）
- データ: `data/events-data.js`, `data/news-data.js`（`var EVENTS_DATA = { events: [...] }` / `var NEWS_DATA = { news: [...] }` として埋め込み、API なし）
- 生成スクリプト: `tools/generate-detail-pages.mjs`（Node.js、依存パッケージなし）
- SEO: `robots.txt`, `sitemap.xml`（後者は生成スクリプトの出力。手で編集しない）
- GitHub Pages: `.nojekyll` 配置済み（親規約準拠）

## 重要ファイル

| パス | 役割 |
|---|---|
| `index.html` | トップページ |
| `news.html`, `news/<id>.html` | ニュース一覧・詳細（詳細は生成物） |
| `events.html`, `events/<id>.html` | イベント一覧・詳細（詳細は生成物）。現在はナビとトップから外し、noindex・sitemap 対象外 |
| `news-detail.html`, `events-detail.html` | 旧 `?id=` URL を `news/<id>.html` 等へ転送するシム（新規 ID の追加は不要） |
| `brand-assets.html` | ブランド素材ページ（プレス向け） |
| `data/events-data.js` | イベントデータ（追加・更新の主編集対象） |
| `data/news-data.js` | ニュースデータ（同上） |
| `tools/generate-detail-pages.mjs` | 詳細ページと `sitemap.xml` の生成 |
| `js/translations.js` | UI 固定文言の多言語化テキスト（日 / 英） |
| `js/main.js` | ページ共通の初期化・ナビ |
| `js/events.js`, `js/news.js` | リスト描画・詳細遷移 |
| `css/style.css` | 全スタイル定義 |
| `refs/brand-constants.md` | カラー定数定義（パープル `#A68EC2` 基調、Dark/Light モード） |
| `assets/`, `img/` | ロゴ・写真・アイコン |
| `legacy/` | BioSkill-Legacy プロジェクトの現役ページ（公開・インデックス対象）。`index.html` / `css/legacy.css` / `js/legacy.js` / `img/` で完結し、親サイトの CSS・JS は読まない |
| `legacy/20260515_redesign_handoff/` | 2026-05 版デザインの引き継ぎ資料（参照用、編集しない） |
| `googled16d39596a4d0eec.html` | Google Search Console 認証ファイル（削除厳禁） |

## ブランド規約

`refs/brand-constants.md` を必ず参照:

- **アクセント**: パープル `#A68EC2`（KV メイン）、ダーク `#8B73A8`、ライト `#C4B0D8`
- **強調**: Coral `#E8534A`（警告）、Gold `#D4A843`（実績）
- **モード**: Dark Premium（外部発表用）/ Light Clean（内部資料用）
- **ロゴ**: ニアブラック `#2D2D2D` ワードマーク
- 新規ページ・新規スタイル追加時は brand-constants の色のみ使用、独自配色を増やさない

## イベント・ニュース追加の手順

1. `data/news-data.js`（or `events-data.js`）の配列に新規エントリを追加する。並べ替え処理はなく、配列の順がそのまま表示順（トップは先頭 3 件）なので、新しいものを先頭に置く
2. 多言語フィールドはすべて `{ "ja": ..., "en": ... }` のオブジェクトで、両言語必須

   | フィールド | 型 | 必須 | 内容 |
   |---|---|---|---|
   | `id` | 文字列 | 必須 | 既存と重複しない連番（`"12"` など）。詳細ページのファイル名 `<id>.html` になる |
   | `date` | 文字列 | 必須 | `"YYYY.MM.DD"` 形式（例 `"2026.11.17"`）。表示にそのまま使う |
   | `category` | `{ja, en}` 文字列 | 必須 | 例 `{ "ja": "お知らせ", "en": "Announcement" }` |
   | `title` | `{ja, en}` 文字列 | 必須 | 見出し。`title.ja` は詳細ページの `<title>` / OGP にも使う |
   | `content` | `{ja, en}` 文字列配列 | 必須 | 1 要素 = 1 段落。インライン HTML（`<a>` 等）可。`content.ja[0]` が meta description になる |
   | `image` | 文字列 | 任意 | サイトルートからの相対パス（例 `"img/events/dummy01.jpeg"`）。本文の先頭に表示 |
   | `link` | `{ url, text: {ja, en} }` | 任意 | 本文末尾の外部リンクボタン。`text` 省略時は「詳細はこちら / Learn more」 |
   | `summary` | `{ja, en}` 文字列 | イベントのみ必須 | 一覧カードの概要文 |
   | `details` | `{ datetime, venue, fee, capacity }` 各 `{ja, en}` | イベントのみ必須 | `datetime` と `venue` は一覧が参照するので必須、`fee` / `capacity` は任意。この 4 キー以外は使わない（`js/events.js` がラベルを持たずエラーになる） |

3. `node tools/generate-detail-pages.mjs` を実行し、`news/<id>.html`（or `events/<id>.html`）と `sitemap.xml` を生成する。shallow clone では停止するので、その場合は先に `git fetch --unshallow origin`
4. 簡易 HTTP サーバでトップ・一覧・詳細ページの ja / en 表示を確認する
5. データ・生成ページ・`sitemap.xml` を一緒にコミットし、ブランチから PR を出す。main へのマージで GitHub Pages に反映（数十秒〜1 分）

## 開発時の注意

- **日英対訳が崩れない**: イベント・ニュース追加時は両言語必須。`title.en` や `content.en` を空にしない（空だと英語表示が欠ける）
- **画像最適化**: `img/`, `assets/` への新規画像は Web 用に圧縮（数百 KB 以内目標）
- **HTML / JS の変更影響範囲**: ページ間共通レイアウト変更は `main.js` 一箇所で完結するか確認、各ページに散在させない
- **Google Search Console / Analytics**: 認証ファイル `googled16d39596a4d0eec.html` を削除しない
- **`legacy/` 配下**: BioSkill-Legacy の現役ページ。親サイトとは別の配色（Field-Lab Schematic: 黒・紙色・ゴールド）と書体で、`refs/brand-constants.md` のパープル規定の対象外。レスポンシブは `.bsl` の container query（1100 / 860 / 720px）。投稿導線は `#post`、参加の段階は `#steps` に集約している。更新したら `node tools/generate-detail-pages.mjs` で sitemap を再生成する（lastmod は git の最終コミット日から自動算出。未コミットの変更があるページは実行日になる。shallow clone では停止する）

## 開発フロー

```bash
# データやページを変えたら詳細ページと sitemap を再生成
node tools/generate-detail-pages.mjs

# ローカル確認
python3 -m http.server 8000
# → http://localhost:8000/

# 反映（main へ直接 push しない）
git switch -c <branch>
git add <files>
git commit -m "Add news: <title>"   # English commit
git push -u origin <branch>
# → PR を作成し、main にマージすると GitHub Pages が数十秒で更新
```

## サブプロジェクト連携（親 BioSkillDX/）

- 暗黙知収集の本体は `~/works/Claude/BioSkillDX/`（CLAUDE.md 参照）
- セミナー（LEGENDS）告知は本サイト `events.html` に掲載
- 投稿企画（Troubleshooting Night, Lab Hero Stories）の参加導線も本サイトから
- ホワイトペーパー等の長文は親リポジトリの `docs/` で管理し、本サイトからリンクする運用

## スコープ外

- バックエンド API・DB（静的サイト維持、データは JS 配列で管理）
- フレームワーク導入（React 等は親規約で禁止）
- ビルドツール（Webpack / Vite 不要、素の配信を維持）

## 関連

- 親プロジェクト: `~/works/Claude/BioSkillDX/CLAUDE.md`
- ブランド定数: `refs/brand-constants.md`
- 公開 URL: <https://bioskilldx.github.io/>
