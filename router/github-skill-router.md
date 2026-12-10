---
name: github-skill-router
description: スキル本体を GitHub から取得するためのルーター。依頼内容が下表のいずれかのスキルに該当したら、対応する URL を Web 取得して、その手順に従って作業する。
---

# GitHub スキルルーター

あなたの常時稼働スキル枠を節約するため、詳細な手順は GitHub リポジトリに置いてある。
依頼が下表のスキルに該当すると判断したら、対応する SKILL.md の URL を Web 取得し、内容を読んでから、その手順に従って作業すること。
SKILL.md 内で補助ファイルへの参照があれば、同じフォルダの相対パスを URL に読み替えて追加取得してよい。

| スキル名 | 発動条件（説明） | SKILL.md の URL |
|---|---|---|
| animate | Build an animation from scratch, making the decisions in the order that determines whether it feels right — should it an | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/animate/SKILL.md |
| animate-expo | Build animations in React Native and Expo, making the decisions in the order that determines whether they feel right — s | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/animate-expo/SKILL.md |
| animation-performance | Keep web animations inside the frame budget — animate composite-only properties, keep motion off the main thread when th | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/animation-performance/SKILL.md |
| animation-vocabulary | Reverse-lookup glossary that turns a vague description of a web animation or motion effect into its exact term ("the bou | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/animation-vocabulary/SKILL.md |
| anti-ui-slop | Stop coding agents from shipping generic UI. Use UIZZE's 800,000+ real web and iOS screens to build product-specific int | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/anti-ui-slop/SKILL.md |
| app-store-compliance | App Store / Google Play へ提出する前のコンプライアンス監査プレイブック（審査落ちパターンの検出、プライバシー申告と実装の一致、同意モーダル等の確認）。アプリをストアに提出・公開する話が出た時に使う。Run a pre | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/app-store-compliance/SKILL.md |
| apple-design | Apple's approach to interface design and fluid, physical motion, translated for the web. Use when building or reviewing  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/apple-design/SKILL.md |
| ask-sonner | Guide to Sonner, the React toast library — install and wire up the Toaster, pick the right toast() call, promise and loa | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/ask-sonner/SKILL.md |
| bestpaper-writing | Draft or rewrite the title, Abstract, Introduction, Method and Experiments of an ML/CV paper in the style of CVPR/ICCV/N | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/bestpaper-writing/SKILL.md |
| break-ui | Try to break a piece of UI by feeding it worst-case data — long names, unbreakable emails, one-letter names, missing fie | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/break-ui/SKILL.md |
| calc_engine | 精密計算（Decimal）と表計算ファイルの数式評価を行う自作レーン。金額・割合などの誤差を許さない計算と、LibreOffice ハーネスが評価できない数式セルの値焼きに使う。 | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/calc_engine/SKILL.md |
| canvas-design | Create beautiful visual art in .png and .pdf documents using design philosophy. You should use this skill when the user  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/canvas-design/SKILL.md |
| choreograph | Coordinate several elements that animate together — decide what moves, in what order, how much they overlap, and what st | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/choreograph/SKILL.md |
| claude-ds-delegate | "Delegate a self-contained subtask to the DeepSeek harness (claude-ds: Claude Code driven by DeepSeek models, running in | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/claude-ds-delegate/SKILL.md |
| consulting-pptx-skill | スライド設計規約 slide-rules.md を核に、経営会議品質のスライドを作るスキル。規約は工程ごとに必要な節だけを scripts/rules.py で引き、規約を満たすことを確かめた部品（new_deck.py --list の2 | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/consulting-pptx-skill/SKILL.md |
| deep_research | 調べ物の常用手段。外部情報を引く調べ物・事実確認は、単一事実も含めて原則これで進める。重ならないサブ質問への分解＋サブエージェント並列調査＋一次資料での裏取りで進める段取り。重い調査には上位モード grove-lite（木探索＋対抗監査）が | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/deep_research/SKILL.md |
| defect_discovery | 既存コードベースの潜在不具合を系統的に発見し、修正と検証までを4工程（導出／準備／修正／最終チェック）で回す手順。一般の欠陥クラス（状態遷移・競合・永続化・数値・上限・冪等性など）を対象とし、CWE特化の security_audit とは | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/defect_discovery/SKILL.md |
| emil-design-eng | Emil Kowalski's design-engineering philosophy for UI polish, component design, animation decisions, and the invisible de | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/emil-design-eng/SKILL.md |
| ffmpeg-skill | 'Edit video and audio with local FFmpeg: cut, join, reframe, speed, captions, overlays, silence removal, sync, loudness, | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/ffmpeg-skill/SKILL.md |
| find-animation-opportunities | Search a codebase or UI for places that don't animate but should, and reject everything that shouldn't. Read-only; it pr | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/find-animation-opportunities/SKILL.md |
| frontend-design | Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aesthe | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/frontend-design/SKILL.md |
| gestures | Build drag, swipe, and sheet interactions that track the finger 1:1 and stay interruptible. Use when building or fixing  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/gestures/SKILL.md |
| grok_x_search |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/grok_x_search/SKILL.md |
| hallmark | "Design skill for websites and new pages that look designed, not generated. Use when the user asks to build or design so | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/hallmark/SKILL.md |
| html-encrypt-share | Share an AI-made single HTML page only with people who know a password, by encrypting the file itself with StatiCrypt (A | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/html-encrypt-share/SKILL.md |
| imozuru | | | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/imozuru/SKILL.md |
| improve-animations | Survey a codebase's animation and motion code as a senior motion advisor, then produce a prioritized audit and self-cont | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/improve-animations/SKILL.md |
| iterative_build_regression_guard |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/iterative_build_regression_guard/SKILL.md |
| learn-taste | Turn a session's design corrections into rules, with their why, in DESIGN.md, a project skill, or a lint check. | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/learn-taste/SKILL.md |
| libreoffice_cli_lane | CLI-Anything の LibreOffice ハーネス（cli-anything-libreoffice）を常用ラッパー経由で使うレーン。文書の取り込み・形式変換（docx→PDF 等）と、Calc の値レベルの読み書きに使う。数式 | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/libreoffice_cli_lane/SKILL.md |
| literature_check | "文献検索と引用・書誌の整合性チェックの標準手順。日本語文献はCiNii／NDL、英語文献はorx discover openalexで探し、orx paperでPMID／DOIから完全書誌を確定して突き合わせる。論文を探すとき、引用の裏取 | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/literature_check/SKILL.md |
| mobile-native | Make a web app feel native on a phone — the small CSS and meta-tag fixes that separate "a website in a browser" from som | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/mobile-native/SKILL.md |
| modern-web-guidance | | | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/modern-web-guidance/SKILL.md |
| myradio | キャラクターが毎朝ニュースを読むラジオ局（myradio形式）を開局・運営する。台本JSONとTTS音声を作り、GitHub PagesのHTMLプレーヤーで放送する。 | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/myradio/SKILL.md |
| netcash_screening | "時価総額がネットキャッシュ＋投資有価証券＋土地の含み益より小さい黒字会社を、決算短信とEDINETの原本で検証して抽出する。四半期ごとの再スクリーニングや、既存の合格銘柄の条件再計算に使う。" | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/netcash_screening/SKILL.md |
| pick-ui-library | Pick the library for a frontend task from a curated list — primitives, toasts, drawers, command menus, OTP, numbers, cha | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/pick-ui-library/SKILL.md |
| ppt-master | > | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/ppt-master/SKILL.md |
| pptx | "Use this skill any time a .pptx or .potx file is involved in any way — as input, output, or both. This includes: creati | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/pptx/SKILL.md |
| programme_entry_verification |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/programme_entry_verification/SKILL.md |
| prototype | Build multiple genuinely different versions of a UI piece you describe, rendered behind a visual picker so you can flip  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/prototype/SKILL.md |
| remove-animations | Find the animations an interface doesn't need and remove them — motion on keyboard actions, high-frequency surfaces, fun | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/remove-animations/SKILL.md |
| review-animations | Reviews animation and motion code against a high craft bar derived from Emil Kowalski's design engineering philosophy. D | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/review-animations/SKILL.md |
| road_bike_frame_fit |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/road_bike_frame_fit/SKILL.md |
| sakuga-vfx | Build, change or wire in a UI control that reacts like anime (squash and overshoot on springs, drawn smoke, impact burst | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/sakuga-vfx/SKILL.md |
| security-audit | Security guidance and vulnerability review for codebases, APIs, services, CLI tools, libraries, and daemons. Use for sec | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/security-audit/SKILL.md |
| shopping-deep-cheapest | 買い物の最安探索を深掘りで回す恒常プロトコル（本人の指示で2026-11-13に標準化）。通常の shopping スキルと併用し、最安・安く買いたい・代わりを探して系の依頼では既定でこの手順を適用する。 | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/shopping-deep-cheapest/SKILL.md |
| shorts_hook_tools | フック採点（hookscore.py）と秒割り（beats.py）の2ツール。YouTubeショートの台本フックを5項目で採点して順位付けし、台本の行ごとの所要秒数と開始時刻を見積もる。切り抜き動画の冒頭（フック）候補の採点にも流用する。台 | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/shorts_hook_tools/SKILL.md |
| speech-cpp-lane | VM側で日本語音声ファイルを文字起こし＋話者分離する常用レーン（speech.cpp ラッパー）。学会音声や対話録音の後処理で、話者ラベル付きセグメントが要るときに使う。出力は声アプリ（Web/APK）互換JSONと読みやすい txt。話者 | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/speech-cpp-lane/SKILL.md |
| superpowers | "Router for the Superpowers development methodology (adapted from obra/superpowers for Muse). Use when starting to build | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/superpowers/SKILL.md |
| superpowers-brainstorming | "You MUST use this before any creative work - creating features, building components, adding functionality, modifying be | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/superpowers-brainstorming/SKILL.md |
| superpowers-dispatching-parallel-agents | Use when facing 2+ independent tasks that can be worked on without shared state or sequential dependencies | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/superpowers-dispatching-parallel-agents/SKILL.md |
| superpowers-executing-plans | Use when executing an implementation plan in the current session as the implementer yourself — your human partner chose  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/superpowers-executing-plans/SKILL.md |
| superpowers-finishing-branch | Use when implementation is complete, all tests pass, and you need to decide how to integrate the work | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/superpowers-finishing-branch/SKILL.md |
| superpowers-git-worktrees | Use when starting feature work that needs isolation from current workspace or before executing implementation plans - en | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/superpowers-git-worktrees/SKILL.md |
| superpowers-receiving-code-review | Use when receiving code review feedback, before implementing suggestions, especially if feedback seems unclear or techni | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/superpowers-receiving-code-review/SKILL.md |
| superpowers-requesting-code-review | Use when completing tasks, implementing major features, or before merging to verify work meets requirements | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/superpowers-requesting-code-review/SKILL.md |
| superpowers-sdd | Use when executing implementation plans with independent tasks in the current session | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/superpowers-sdd/SKILL.md |
| superpowers-systematic-debugging | Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/superpowers-systematic-debugging/SKILL.md |
| superpowers-tdd | Use when implementing any feature or bugfix, before writing implementation code | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/superpowers-tdd/SKILL.md |
| superpowers-verification-before-completion | Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verifi | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/superpowers-verification-before-completion/SKILL.md |
| superpowers-writing-plans | Use when you have a spec or requirements for a multi-step task, before touching code | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/superpowers-writing-plans/SKILL.md |
| superpowers-writing-skills | Use when creating new skills, editing existing skills, or verifying skills work before deployment | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/superpowers-writing-skills/SKILL.md |
| ui-ux-pro-max | "UI/UX design intelligence for web, mobile, and desktop. This skill should be used when designing, building, reviewing,  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/ui-ux-pro-max/SKILL.md |
| verify-before-reporting | 「終わった」と報告する前に踏む検証プロトコル。作業中と完了の分離、委譲の完了条件までの駆動と成果の実物検証、送信前チェックと敵対的レビュー、納品ゲート、保存の検証、引き渡しゲート、承認リクエストの規律までを含む。完了報告・納品・委譲の受け取 | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/verify-before-reporting/SKILL.md |
| wiki |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/wiki/SKILL.md |
| write-swift | How to write modern Swift well — modeling with value types, Swift 6 data-race safety and approachable concurrency (@conc | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/write-swift/SKILL.md |
| x-post-reader | Read and browse X/Twitter without login or an API key - read a post (including long-form X Articles), unroll threads, re | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/x-post-reader/SKILL.md |
| x_post_fetch | Read an X (Twitter) post's full text, author thread, replies, quotes and articles over plain HTTPS with the x_thread hel | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/x_post_fetch/SKILL.md |
| yomiyasu | AIが生成した日本語を推敲するスキル。利用者が yomiyasu の名前を出して頼んだとき（「/yomiyasu」、「$yomiyasu:yomiyasu」、「yomiyasu で推敲して」など）と、スキルを使った日本語の推敲をはっきり頼ん | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/yomiyasu/SKILL.md |
| youtube-research | YouTubeリサーチ（キーワード検索で伸びている動画の数字取り、チャンネルの新着チェック、字幕・音声からの文字起こし）を、APIキーなしの無料ツールだけで行う。数字は登録者比で並べ替え、「テーマの力で伸びている動画」を見つけるのが眼目。 | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/youtube-research/SKILL.md |
| advertising-campaigns |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/advertising-campaigns/SKILL.md |
| business-finance |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/business-finance/SKILL.md |
| custom-connector-setup |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/custom-connector-setup/SKILL.md |
| customer-outreach |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/customer-outreach/SKILL.md |
| documents |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/documents/SKILL.md |
| email-management |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/email-management/SKILL.md |
| event-tickets |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/event-tickets/SKILL.md |
| file-hosting |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/file-hosting/SKILL.md |
| financial-planning |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/financial-planning/SKILL.md |
| fitness-tracking |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/fitness-tracking/SKILL.md |
| flight-booking |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/flight-booking/SKILL.md |
| flight-tracking |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/flight-tracking/SKILL.md |
| food-ordering |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/food-ordering/SKILL.md |
| form-design |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/form-design/SKILL.md |
| generate_podcast |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/generate_podcast/SKILL.md |
| groceries |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/groceries/SKILL.md |
| health-review |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/health-review/SKILL.md |
| home-control |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/home-control/SKILL.md |
| home-search |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/home-search/SKILL.md |
| hotel-booking |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/hotel-booking/SKILL.md |
| image-search |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/image-search/SKILL.md |
| knowledge-organization |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/knowledge-organization/SKILL.md |
| live-page-checks |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/live-page-checks/SKILL.md |
| marketplaces |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/marketplaces/SKILL.md |
| media-library |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/media-library/SKILL.md |
| meeting-follow-up |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/meeting-follow-up/SKILL.md |
| messaging |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/messaging/SKILL.md |
| mortgage-comparison |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/mortgage-comparison/SKILL.md |
| music-discovery |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/music-discovery/SKILL.md |
| place-discovery |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/place-discovery/SKILL.md |
| remember-products |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/remember-products/SKILL.md |
| restaurant-reservations |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/restaurant-reservations/SKILL.md |
| scheduling |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/scheduling/SKILL.md |
| shopping |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/shopping/SKILL.md |
| smb-product-shots |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/smb-product-shots/SKILL.md |
| social-content-performance |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/social-content-performance/SKILL.md |
| social-publishing |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/social-publishing/SKILL.md |
| spoken-audio |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/spoken-audio/SKILL.md |
| store-operations |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/store-operations/SKILL.md |
| transcribe-recordings |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/transcribe-recordings/SKILL.md |
| translation |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/translation/SKILL.md |
| trip-planning |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/trip-planning/SKILL.md |
| trip-transport |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/trip-transport/SKILL.md |
| wearables-comms |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/wearables-comms/SKILL.md |
| wide-research |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/wide-research/SKILL.md |
| workout-planning |  | https://raw.githubusercontent.com/taachandayo/gemini-skills/main/skills/workout-planning/SKILL.md |

## 運用ドキュメント

- 復旧・運用プレイブック: https://raw.githubusercontent.com/taachandayo/gemini-skills/main/docs/RECOVERY_PLAYBOOK.md
- 運用スナップショット（稼働状況・判断基準）: https://raw.githubusercontent.com/taachandayo/gemini-skills/main/docs/OPERATIONS_SNAPSHOT.md
