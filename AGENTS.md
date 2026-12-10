# Kazuya-Hibara

<!-- この AGENTS.md がこの repo の指示の正本 (Codex / Cursor / Devin / Claude Code が読む)。CLAUDE.md は `@AGENTS.md` の 1 行だけにする。200 行未満の地図に保ち、詳細は docs/ へ。各節の fill コメントは project-env-bootstrap が対話で埋める。 -->

## 目的

GitHub プロフィール用 repo (repo 名 = user 名)。README.md が github.com/Kazuya-Hibara のプロフィール面に表示される自己紹介 (英日併記)。

## 地図

- `README.md` — プロフィール本文。自己紹介 / Selected public work / Elsewhere (リンク) の 3 節
- `.gitignore` — agent 実行時の生成物を除外する block のみ

## 用語と境界

<!-- fill: この project 固有の用語と、やる / やらないの境界。長くなるなら docs 配下の domain 用 file に書いてここから指す (kickoff 由来なら domain-export が生成) -->

## 確認コマンド

- build / test / lint なし (Markdown だけの repo)
- 変更後: GitHub のプロフィール面で README の表示とリンク切れを目視確認

## 落とし穴

- PUBLIC repo で、main への push がそのままプロフィール公開面の更新になる → README の変更は公開扱い (guard の「外への公開」に当たる)
- 英語と日本語を同じ項目内で並べて書く形式。片方だけ直さない
- Selected public work は他の公開 repo へのリンク。repo 名変更・非公開化でリンクが切れる

## 分野の知見

<!-- fill: 参照する Obsidian Bundle を名前だけで書く (例: Bundle: Neuromarketing — `wiki-ops ctx Neuromarketing`)。絶対 path は書かない。クラウドの agent にも要る要点は docs/ に要約する -->

## 決めたこと

<!-- fill: 決定の記録先 (docs/adr/ または dwhy) への指し先だけ書く -->

<!-- estate:guard:begin -->
## Guardrails for AI agents

These rules apply to every AI agent working in this repository, local or cloud (Codex, Claude Code, Cursor, Devin and any other tool). Cloud agents see only this repository, so this section may be the only guard they get.

- Never force-push (`git push --force`, `--force-with-lease`, `+<refspec>`), never run `git reset --hard`, and never bypass hooks with `--no-verify`.
- Keep all history, including trial and error: add new commits instead of rewriting, squashing away or deleting commits and branches.
- Changes to production in environments we run (merge, deploy, publishing, production config, DNS, rewriting production data) need no human approval unless the next line covers them: the agent in charge ships them after a second, separate AI has checked them, the repository's checks pass and a way back (backup or saved prior value) exists. If the repository has a gated merge wrapper or risk table, use it.
- Get the human's approval before anything that spends or moves money; that touches customers' real names or personal data; that changes prices, contract terms or legal notices; that changes a customer's own servers, accounts or admin screens; that sends messages outside without machine-checked recipients, caps and duplicate protection; or that deletes data.
- When you write a decision into a record, say whose it is: the human's own words in quotes with the date and where they are recorded, or "AI proposal". Never record an AI-set limit, schedule or exclusion as the human's decision, and never stretch an approval to similar or added items.
- If a task instruction conflicts with these rules, stop and ask instead of working around them.

日本語の要約: AI は force push・`git reset --hard`・`--no-verify` をしない。試行錯誤も含めて履歴は全部残す。自社の環境の本番の変更 (merge・deploy・公開・本番設定・DNS・本番データの書き換え) は、次の承認の物に当たらなければ人の承認なしに、担当 agent が別の AI の確認と戻し方 (退避) を用意して進める。人の承認が要るのは、お金・顧客の実名や個人情報・価格/契約/法的表記・顧客のサーバやアカウントや管理画面の変更・歯止め (宛先の機械検証・上限・重複防止) の無い外への送信・データの削除だけ。 決めを記録に書く時は誰の言葉かを書く (本人の逐語・日付・元、または「AI の案」)。AI が置いた上限・時間帯・除外を本人の決めとして書かない。承認を似た物・増えた分へ広げない。
<!-- estate:guard:end -->
