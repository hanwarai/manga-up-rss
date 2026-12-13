# CLAUDE.md

マンガUP!（manga-up.com）の無料エピソードを Atom フィードとして配信する GitHub Pages。

**このリポジトリは配信先の Pages だけを持つ。** フィードを生成するコード・`feed.csv`・テンプレート・テスト・依存はすべて [hanwarai/rss](https://github.com/hanwarai/rss) の `sites/manga_up/` にある。購読 URL を変えずに生成側を 1 リポジトリへ集約するための構成。

出力 URL: `https://hanwarai.github.io/manga-up-rss/{titleId}.xml`

## このサイト特有の注意

**話に日付が無い。** entry の日付は seed にした前回のフィードから引き継ぐ。**seed が取れないと毎回すべての日付が実行時刻に書き換わり、購読側で全話が新着として流れる。** 他サイトでは seed は 404 回避のためだが、ここでは日付の保存が主目的。

`feeds/` を空にしての再構築や、`PAGES_BASE_URL` を間違えての実行は、購読者に全話を再通知することになる。

## ワークフロー

**`publish-from-monorepo.yaml`** — 配信。main への push、12 時間ごとの schedule、`workflow_dispatch` で起動する。

`hanwarai/rss` を checkout（自リポジトリは checkout しない）→ 公開中の `feeds/*.xml` を curl で seed → `uv run python -m sites.manga_up` → `sites/manga_up/feeds/` を Pages にデプロイ。

- `hanwarai/rss` は public なので既定の `GITHUB_TOKEN` で checkout できる。**PAT は不要**
- 読む `feed.csv` も `resolve-uv-version.sh` も rss 側。checkout でワークスペースが rss の内容に置き換わるため
- seed は `feed.csv` の ID（`[0-9]+`）に限る。グロブで拾うと `feed.csv` から消した作品が復活する。`index.html` は毎回生成されるので seed しない
- 取得が全滅して index が空になる場合、`rsskit.render_index()` が `ValueError` で止める。build が落ちれば前回のデプロイが残る
- scheduled run の失敗は `notify-failure` が `ci-failure` ラベルの Issue に起票する

**`ci.yaml`** — PR ゲート。actionlint と、二重波括弧が一重に潰れた式を弾く guard だけを回す。**ジョブ名 `check` を変えると branch protection の必須チェックが報告されず、PR が永久に pending になる**。

**`dependabot-auto-merge.yaml`** — non-major の Dependabot PR に auto-merge を有効化する。`certifi` / `tzdata` は日付バージョニングで年をまたぐ更新が major に分類されるため例外。

## Gotchas

- **`dependabot-auto-merge.yaml` を `pull_request_target` にしない。** GitHub が public リポジトリでの `pull_request_target` を既定で禁止する event policy を入れ、2026-12-02 から強制している。使うと `startup_failure` になり 1 ステップも走らない
- **`hanwarai/rss` への push ではこのワークフローは起動しない**。GitHub は他リポジトリの push をイベントにしないため、生成コードの修正が配信に出るのは最大 12 時間後の schedule 実行か手動 dispatch
- **`GITHUB_TOKEN` 名義でマージされたコミットも起動しない**。`github-actions[bot]` が起こしたイベントは新しい run を作らないという GitHub の仕様。人間のトークンでマージした場合は通常どおり起動する
- **`uses:` の行は各ワークフローファイルに重複させたまま**にする。dependabot の github-actions エコシステムは `.github/workflows/` とルートの `action.yml` しか走査しないため、composite action へ切り出すとバージョン追跡から外れる（dependabot-core#9788）
- `publish-from-monorepo.yaml` を変更する PR は、その変更が動くかを PR 上で検証できない。マージ後に `workflow_dispatch` で 1 回回して確認する
