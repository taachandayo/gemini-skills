# この環境での使い方（CLAUDE_NOTES）— superpowers Muse 版の調整記録

## 配置マップ（上流 → Muse）

| 上流スキル | Muse スキル | 調整 |
|---|---|---|
| using-superpowers | superpowers（ルーター） | SessionStart 前提を「作業開始時に読む」運用へ書き換え。Red Flags 表は上流のまま |
| brainstorming | superpowers-brainstorming | ビジュアルコンパニオン（ローカルサーバ）を不採用にし、HTMLウィジェット／Space のモックアップ提示へ置換。scripts/ と visual-companion.md は同梱しない |
| writing-plans | superpowers-writing-plans | 相互参照の名前だけ置換 |
| executing-plans | superpowers-executing-plans | 相互参照の名前だけ置換 |
| test-driven-development | superpowers-tdd | 相互参照の名前だけ置換 |
| systematic-debugging | superpowers-systematic-debugging | 相互参照の名前だけ置換（find-polluter.sh は VM の bash でそのまま使える） |
| subagent-driven-development | superpowers-sdd | Model Selection 節を「Dispatch Sizing」に書き換え（全サブエージェント同一モデルのため、階層の代わりにブリーフの質と分離で買う）。プロンプト雛形の model フィールドを削除。補助スクリプト（task-brief 等）は git リポジトリ相手なら VM で使える |
| dispatching-parallel-agents | superpowers-dispatching-parallel-agents | 相互参照の名前だけ置換（実体は subagent.spawn の並列起動） |
| verification-before-completion | superpowers-verification-before-completion | 無変更に近い（AGENTS.md の「自己申告は主張、検証は痕跡」と同方向） |
| requesting-code-review | superpowers-requesting-code-review | レビュアーは subagent.spawn で立てる |
| receiving-code-review | superpowers-receiving-code-review | 相互参照の名前だけ置換 |
| using-git-worktrees | superpowers-git-worktrees | ネイティブツール優先（Step 1a）は Muse では常時不適用と明記し、git worktree 手順を正とした |
| finishing-a-development-branch | superpowers-finishing-branch | 相互参照の名前だけ置換 |
| writing-skills | superpowers-writing-skills | 方法論は保持。配置先の実例（~/.claude/skills 等）はハーネス側の話として読み替えること |
| diagnosing-superpowers | **取り込まない** | プラグインのブートストラップ診断用で、フックの無いこの環境では対象自体が存在しないため |

## DS 版との違い
- deepseek-tools.md（モデル階層の対応表）は Muse では無意味なので含まない
- テレメトリのオプトイン化（DS-1）は、コンパニオン自体を外したため不要になった
- プラグイン機構（marketplace / hooks）は使わない。スキル発見は Muse の skill_search に委ねる

## 運用メモ
- 上流本文の「圧」の強い言い回し（EXTREMELY-IMPORTANT 等）は調整済み資産として改変していない（ルーターの骨格と Red Flags は意図的に保持）
- 本人の指示・AGENTS.md が常に優先。スキルと衝突したら本人の側に従い、その旨を一言伝える
