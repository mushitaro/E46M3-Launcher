# TSUNAGI///Manifold

<!-- BEGIN:tsunagi-m — tsunagi-m の scripts/check.mjs --write が書く。手で直さない -->
## TSUNAGI///M

このリポジトリは **TSUNAGI///Manifold**。TSUNAGI///M の接点の一つで、車とユーザーをつなぐ。

- TSUNAGI///M は、ツール（七つのカテゴリのアプリ）、M の土台、土台の上の Mainstay、M の接点でできている（運営者、2026-11-12。七つ目の MANA は 2026-12-21 に足した）。**土台**は、本人・利用権・委任とエンジンの口を、全部の Mainstay に同じ口で出す。本番は `tsunagi-m.pages.dev` で本人・利用権・委任を持ち、m3 は 2026-11-28 からそのクライアント（住所 `m.tsunagi.app` はまだ向けていない）。**Mainstay** は、M の道具を自分の事業で回す会社（今は **m3** と **GREN BLUE**）。m3 に特別な入口は無い。**接点**は二つ：**Matrix** は LLM とツール、**Manifold** は車とユーザーをつなぐ。
- カテゴリごとに PUBLIC 群と ACW 群（AGENTS Co-WORKS）があり、どちらも誰でもサインインせずに使える（運営者、2026-12-02）。見える所では「ACW 版」と呼び、識別子（`preview`、`owner_preview`、`/mcp/works`）は変えない。AI を使える機能（Matrix コネクタ、SYNC、記録の送信）は、MESH で MOROMI を仕込んでサインインした人のもの（利用権 `owner_preview`）。Matrix の public はログイン不要のロジックだけで、Matrix コネクタはその人が開いている ACW 版をその人の AI と動かす。
- 書き込み・フラッシュと、新しい機器の接続の許可は、アプリの画面で人が行う。LLM のツールにしない。画面で一度許可したケーブルのつなぎ直しと切断、ACW 版どうしの切り替えは、オーナーが声で頼めばよい（運営者、2026-10-28）。
- 開発の規範は tsunagi-m リポジトリの Skill で、正本はそこだけ。最初に `tsunagi-m` を読み、その索引から場面の Skill を選ぶ。Claude ではプラグイン `tsunagi-m`、ほかのクライアントでは `../tsunagi-m/skills/<名前>/SKILL.md`（手元に無ければ GitHub の `mushitaro/tsunagi-m`、private）を読む。このリポジトリに Skill の写しを置かない。
- 仕事を終える前に、`tsunagi-m-project` の「終わった、と言える条件」を通す（コード、コメント、README、この AGENTS.md、docs、Skill、法務文書、カタログ、検査、リリース）。
- ずれの検査：`node ../tsunagi-m/scripts/check.mjs e46m3-launcher`
<!-- END:tsunagi-m -->

EONON GA9450B（FF-5000）ヘッドユニット向けの Android ランチャー。M ツールを Trusted Web
Activity として開く。`app-launcher/` が APK、`device-extract/` がヘッドユニットの調査結果。

Gradle / Kotlin。**`targetSdk 27` はヘッドユニット自身の API 水準に合わせた固定**で、上げない。
更新はバイナリに焼いたリリース URL からの OTA。

## 参照するスキル

| 何を決めるとき | スキル |
|---|---|
| アプリ名・short_name・アイコンの選定 | `tsunagi-m-release` |

## この repo の決まり

- **TWA の asset link は production の URL に縛られている。**開く先の URL を動かすと
  Chrome のツールバーが出る（どこにもエラーは出ない）。`tsunagi-m-release` の
  「出荷済みの URL は動かさない」はこの repo のために書かれている。
- ヘッドユニットの CSS 実寸は約 683×400。計器アプリ側では**ワイドに入らない**幅で、
  スマホと同じ一枚ずつのレイアウトになる（`tsunagi-m-design` のタブレット帯を参照）。
