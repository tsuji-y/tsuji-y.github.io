# Handoff: 個人ページ tsuji-y.github.io の構築
_更新: 2026-12-09 / by: claude@mac-mini / ブランチ: main_

## 作業中クレーム
- なし

## 分業マップ
- claude: 全域（サイト実装・検証・git 初期化）
- 共有（変更は要調整）: なし

## 目的 / 指示
- Google Sites（https://sites.google.com/view/yuki-tsujimura/home）と researchmap（https://researchmap.jp/tsujimura-yuki）の内容をもとに、GitHub Pages で個人ページを実装する。
- ユーザー確定事項（2026-08-22）: リポジトリ名 `tsuji-y.github.io`（ユーザーページ方式）／素の HTML/CSS（ビルド不要）／英語メイン＋日本語版（`/` と `/ja/`）／旧作業場所だった Drive の `Research/` 消失は意図的な再編で対応不要。
- 参考にする予定だった `ap_info_base`（Next.js 構成）は Drive 再編で参照不能になったため、より軽い素の HTML/CSS 構成を採用（ユーザー承認済み）。

## 進捗ログ
- 2026-08-22 by:claude@MacBookAir: researchmap API から全プロフィール取得（学位・研究歴5・報告7・研究費2・学会2・ORCID）。Google Sites 3ページ（home/research/kamidanomi）を逐語取得。神頼みページの全25リンクをURL付きで確保。
- 2026-08-22 by:claude@MacBookAir: コンテンツ・デザイン仕様書を確定（scratchpad/site-spec.md、セッション限りの一時ファイル）。日英8ページ構成＋assets/style.css＋404。
- 2026-08-22 by:claude@MacBookAir: coder（Sonnet）が実装完了。自己検証全PASS（内部リンク56件解決・仕様逐語122ブロック一致・axe違反0・320pxで横スクロールなし・ライト/ダーク目視確認）。
- 2026-08-22 by:claude@MacBookAir: 本体プレビュー検証PASS（全9ページ: lang/title/h1・言語切替の相互対応・日英件数対称〈News4・報告7・CV12・リソース28リンク〉・ダークモード実表示目視）。
- 2026-08-22 by:claude@MacBookAir: reviewer（Sonnet）独立検証PASS — researchmap JSON との経歴突合で意味を変える誤りゼロ。外部リンク生存確認で真の404を2件検出。
- 2026-08-22 by:claude@MacBookAir: 404の2件を修正（元 Google Sites 由来の切れリンク）: 土井先生のノート → https://shohei-doi.github.io/quant_polisci/（後継サイト・実地確認済み）／ProQuest Congressional Help → Wayback Machine 2024-07-24 スナップショット（本家消滅のためアーカイブ版と明記）。修正後の URL は到達確認済み。
- 2026-08-22 by:claude@MacBookAir: git init（main）・初期コミット fc3fa64（13ファイル）。
- 2026-08-22 by:user: gh CLI 導入・認証（パスワード認証廃止によるpush失敗を解決）。GitHub リポジトリ作成・push 完了、https://tsuji-y.github.io/ 公開確認済み。
- 2026-08-22 by:claude@MacBookAir: ユーザー依頼で「実際に使用中の主要データセット」を神頼みへ追加（508389e）。選定根拠は research-repo-guide スキルの data カタログ（共有 data/ の54データセット）。追加: @unitedstates congress-legislators / PIPC Roll-Call DB / Center for Effective Lawmaking / Congressional Record 演説コーパス（Stanford）/ LobbyView / MapLight / DCinbox / CBO・GAO / DIME ＋新セクション「予算・連邦支出」（USAspending・House Disbursements）。全URL実地確認済み（CBO・GAOの403はボット対策で実在）。日英対称性を機械検証（41リンク・10セクション・37項目で順序まで一致）。
- 2026-08-22 by:claude@MacBookAir: Explore によるローカル走査（~/Documents/研究・~/git）完了。直接証拠つきの追加候補3件（Brookings Vital Statistics・Congress.gov API・LegiScan）を第二弾として追加。日英対称を再検証（44リンク・10セクション・40項目で順序まで一致）。※走査で判明した注意: data_collect/scrape_PressRelease.R と agendas/codes/scrape_nyt.R に API キーが平文埋め込み（git 管理外だが rotation 推奨・ユーザーに報告済み）。

- 2026-08-23 by:claude@MacBookAir: 検索インデックス対応一式を実装。Search Console 所有権確認ファイル（googled2266f1ad4a65e8e.html）・sitemap.xml（8ページ・hreflang alternates 付き）・robots.txt・全8ページに canonical + hreflang 相互タグ・日英ホームに JSON-LD（schema.org Person、researchmap/ORCID/GitHub/ResearchGate への sameAs）。canonical=og:url の一致と JSON-LD の妥当性を機械検証済み。残るユーザー操作: Search Console で「確認」→ sitemap.xml 送信 → URL 検査でインデックス登録リクエスト、および researchmap 等のプロフィールに新サイト URL を掲載。
- 2026-12-05 by:claude@mac-mini: 研究ページ（日英）に「データとツール」節を追加し、米国大統領文書エクスプローラ（`/presidential-documents/`。別の公開リポジトリ tsuji-y/presidential-documents の Pages）へリンクした（7bd40ae）。フッターの最終更新を 2026年12月に。
- 2026-12-05 by:claude@mac-mini: ユーザー依頼で、トップ（日英）の「Looking for／探しもの」欄（1960年代の米国新聞のテキストデータの情報募集）を削除（88bb8f4）。公開サイトで日英とも欄が消え、フッターが 2026年12月になったことを確認済み（Pages デプロイ成功・キャッシュ回避なしの URL でも反映）。
- 2026-12-09 by:claude@mac-mini（eo_database の本体セッション）: ユーザー依頼で米国大統領文書エクスプローラを公開停止（Pages 削除・リポジトリ非公開）したので、研究ページ（日英）の「データとツール」節を外した（9356bb6）。再公開するときは 9356bb6 を revert する（アプリ側の手順は `~/git/presidential-documents/.agents/handoff.md`）。

## 現状
- サイトは公開・運用中（https://tsuji-y.github.io/）。進行中の作業なし。

## 次の一手
- [x] Explore の結果を確認し、カタログ外の追加候補（あれば）をユーザーに提案 → claude（第二弾として 64c4940 で追加済み）
- [ ] 任意: 顔写真を `/assets/photo.jpg` に配置（index.html / ja/index.html のコメントスロット参照）
- [ ] 任意: CV PDF を `/assets/cv.pdf` に配置（cv/index.html / ja/cv/index.html のコメントスロット参照）

## 申し送り（エージェント間）
- なし

## 注意・決定事項
- 掲載内容は researchmap（2026-04 更新）を正とする。Google Sites は「D1」表記など古い。
- 論文業績は未登録のため Publications 欄は置いていない（報告は Conference presentations として記載）。
- メールは spam 対策で `[at]` 表記・mailto なし。
- SPRING GX は研究歴では 2023-04〜2024-08、研究課題としては 2023〜2026 年度と researchmap 上で期間が異なるが、本人登録どおり転記（サイトもこれに従う）。
- KAKENHI（JP25KJ0949）の「Principal Investigator」表記: researchmap の JSON に role フィールドの明記はないが、特別研究員奨励費は制度上本人が代表者のため正確（reviewer 指摘の記録）。
- EN CV の「Ph.D. program 2023–present」は修士取得 2023-03 からの進学時期で、researchmap の affiliations に開始日の登録はない（日英とも同じ扱いで一貫）。
- このリポジトリは公開前提。`.agents/handoff.md` も push すると公開される — 非公開にしたい場合は push 前に `.gitignore` に `.agents/` を追加して `git rm -r --cached .agents` すること。
- 旧 `~/git/MyPage`（2023年の Bootstrap テンプレート試作・git 未管理）は流用しない。
- push は gh 認証済みで Claude が代行できる（MacBookAir で 2026-08-22 設定、Mac mini でも 2026-12-05 に push 成功）。
- 同じ作業フォルダを複数の Claude セッションが同時に触ることがある（2026-12-05 に実例）。コミットは対象ファイルを名指しで add し、`git add -A` は使わない。
