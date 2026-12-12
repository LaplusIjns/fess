# 「個人用コンテキスト基盤サーバー」への反論的な市場・価値レビュー

調査日: 2026-12-12。この調査で使ったのは Web 検索のスニペットと一部ページの取得結果。二次情報やベンダーのブログに頼った箇所は、そのたびに注記した。

## Q1. プラットフォームに吸収されるリスク(大手のメモリ・コネクタ動向、ロックインの動機、規制)

### 要点
大手 4〜5 社はいずれも 2026 年中に「自社内の個人コンテキスト」を急速に強化した。他社からの取り込み(import)には積極的だが、書き出し(export)や API による外部連携には消極的で、構造上「データは入るが出ていかない」形になっている。中立なメモリサーバーにとって最大の脅威は大手による「機能の吸収」ではない。大手がユーザーの主要データ源(Gmail/Photos、M365、iCloud)をすでに握っていることのほうが大きい。規制(DMA/GDPR 20条)は追い風だが、効果は遅く、範囲も狭い。

### 出典つきの事実
- Google は 2026-01-14、Gemini「Personal Intelligence」を米国でベータ公開した。Gmail と Google Photos などをつなぎ、Gemini の全モデルから使える。個人アカウントのみが対象で、Workspace(企業・教育)は対象外。初期設定はオフ。Google 自身が「over-personalization(過剰なパーソナライズ)」を既知の課題として認めている。— [Google blog](https://blog.google/innovation-and-ai/products/gemini-app/personal-intelligence/?hl=fr), [Fortune](https://fortune.com/2026/01/14/google-gemini-ai-personal-assistant-gmail-photos-youtube-history-personal-intelligence/)
- Anthropic は 2026-03-02、メモリ機能を無料プランにも開放し、ChatGPT や Gemini などから記憶を取り込むツールを出した。他社チャットボットでプロンプトを実行し、その出力を Claude に貼り付ける方式。ChatGPT が無料版に広告を入れたことへの対抗策と報じられている。— [MacRumors](https://macrumors.com/2026/03/02/anthropic-memory-import-tool/), [9to5Mac](https://9to5mac.com/2026/03/02/free-claude-users-can-now-use-memory-and-import-context-from-rivals/)
- Gemini は 2026-03-26 に、ChatGPT と Claude の履歴を取り込む機能を出したと報じられている(二次ブログ)。ある二次情報によると、この import は一方向で、EEA・英国・スイスでは使えない。— [mywrittenword](https://mywrittenword.com/2026/03/27/gemini-chatgpt-claude-memory-import-portability-2026/), [memx.app](https://memx.app/blog/ai-memory-wars-who-owns-your-memory/)(memx はメモリ製品の販売元なので、主張には利害が絡む)
- 「Claude は ChatGPT/Gemini/Grok から、Gemini は ChatGPT/Claude から取り込める。市場首位の ChatGPT はどこからも取り込まない」とする比較記事がある。ChatGPT のメモリ export については、「2026 年 3 月に JSON で出せるようになった」とする情報と「標準のデータ export に保存済みメモリは含まれない」とする情報があり、食い違っている。— [remyndai](https://remyndai.com/blog/ai-memory-chatgpt-claude-gemini-compared/), [open-context.dev](https://open-context.dev/blog/ai-context-portability/)(いずれも二次情報。公式 FAQ では確認できていない)
- 7 製品(ChatGPT Memory、Claude Projects/memory、Claude Tag、Gemini saved info、Cursor rules/memories、Cognee 1.0、ByteRover)の移植性を比べた記事(2026 年 7 月)の結論は、「2026 年 7 月時点で、実用的な AI メモリの移植性は存在しない」「移行計画は『最初からやり直す』」。大手の export は部分的か、そもそも無い。OSS 系(Cognee、ByteRover)は構造を保つが、実装が 1 つしかないので「標準ではなく方言」だとしている。MCP のロードマップにメモリの項目は無い、とも指摘している。— [DEV Community, Stan Tyan](https://dev.to/stantyan/i-tested-7-ai-memory-products-for-portability-all-7-lock-you-in-31pm)(実際に移行を試したのではなく、ドキュメントを確認した記事)
- 同じ記事は Zapier の調査を引いている(米国の経営層 542 人)。81% が AI ベンダーへの依存を懸念し、主要ベンダーを混乱なく切り替えられるのは 6% だけ。移行を試した人の 58% が「失敗した、または想定よりはるかに大変だった」と答えた。— [DEV Community](https://dev.to/stantyan/i-tested-7-ai-memory-products-for-portability-all-7-lock-you-in-31pm)(Zapier の原典は未確認)
- Microsoft Copilot のメモリは各ユーザーのメールボックスの隠しフォルダに保存される。Purview の保持ポリシーの対象外で、監査ログも残らない。プレビュー段階だが、初期設定でオンになっているとの報告がある。— [memx.app](https://memx.app/blog/ai-memory-wars-who-owns-your-memory/)(二次情報。未検証)
- Apple Intelligence の「personal context(個人の文脈)」と「アプリをまたぐ操作」は、公式ページでまだ「開発中」と書かれているとの報告がある。— [memx.app](https://memx.app/blog/ai-memory-wars-who-owns-your-memory/)
- 規制: 欧州委員会の DMA レビュー(SWD(2026)123、2026-04-28)は、「AI サービスとの、また AI サービス同士の相互運用性」を利害関係者の意見が最も割れた論点に挙げ、クラウドと AI を今後の重点分野とした。ゲートキーパーは第 6 条 9 項(データポータビリティ)に基づく API を拡充した、とも書いている。— [EC DMA Review SWD](https://digital-markets-act.ec.europa.eu/document/download/788ff6d9-f0bf-47d2-80a8-611d5ee5bc51_en)
- 2026-07-16 に欧州委員会が Google に対し、Android での AI アシスタント相互運用(6 条 7 項)と検索データ共有(6 条 11 項)について拘束力のある特定決定を出した、と報じられている。データ提供は 2027 年 1 月、Android の開放は 2027 年 7 月からとされる。ただし欧州委員会の一次資料では確認できていない。— [AI Bacon](https://aibacon.net/posts/eu-dma-google-android-ai-assistant-interoperability-search-data.html), [andrew.ooo](https://andrew.ooo/answers/eu-dma-google-android-ai-assistants-what-changes-july-2026/)
- GDPR 20 条は「構造化され、一般的に使われ、機械で読める形式」での提供を求める。テキスト要約しか出せない export がこの要件を満たすかは疑わしい、という指摘がある。— [DEV Community](https://dev.to/stantyan/i-tested-7-ai-memory-products-for-portability-all-7-lock-you-in-31pm)

### 推論
- 大手にとってメモリは乗り換えコストそのものである。だから import は顧客を奪う武器として出し、export は最小限にとどめる。この非対称は今後も続く見込みが高い。Anthropic と Google が import を出したのは他社のユーザーを奪うためで、中立化の流れと読むのは誤り。
- 一方で、ここに中立サーバーの存在意義もある。どの社も「自社に取り込む」ことしかしないので、「全社に配る」役は構造的に空いている。ただし大手が MCP クライアントとして外部メモリを読むかぎりは、中立サーバーは「数あるコネクタの 1 つ」にすぎない。システムプロンプト級の深い統合(自動での想起・保存)は各社のネイティブメモリが優先される。Ask HN でも「メモリ用 MCP は提供元と深く統合されていないので部分解にとどまる」と議論されている([HN](https://news.ycombinator.com/item?id=44798987))。
- 本当の脅威は Google(Gmail/Drive/Photos)、Microsoft(M365/Graph)、Apple(端末内データ)である。各社はすでに一次データを持っているので、ユーザーが「自分のサーバーにメールを集める」動機が弱い。
- 規制はすぐには効かない。DMA が対象にするのはゲートキーパー(Google・Apple・Microsoft・Meta など)で、2026 年末時点で OpenAI や Anthropic は対象外と見られる(未確認)。日本には同等の強制力を持つ規制が見当たらない。

### 未解決
- ChatGPT のメモリ export/import の現状を OpenAI 公式で確認できなかった。
- OpenAI の 2026 年後半のメモリ刷新(「2026 年 6 月にアーキテクチャを作り直した」との未検証情報がある)と、Apps/コネクタ戦略の詳細は確認できていない。
- EU Data Act(2025-09 施行)が AI チャットのメモリに当てはまるかを論じた一次資料は見つからなかった。
- Microsoft の Copilot Memory と Graph コネクタの公式の仕様は確認できていない。

## Q2. 需要の証拠(ベンダー中立なメモリは本当に求められているか)

### 要点
開発者のあいだで「AI ツールをまたいでメモリを共有したい」という声と、それに応える小さなツールは大量にある(HN の Show HN が続出している)。資金も集まっている(mem0 は 2,400 万ドル)。ただしその多くは、アプリ開発者向けのインフラ(B2B2C の SDK)としての需要である。一般の個人が「中立なサーバー」にお金を払うという強い証拠は見つからなかった。

### 出典つきの事実
- mem0 は Seed と Series A で計 2,400 万ドルを調達した(2025 年 10 月発表。Basis Set、Peak XV、YC、GitHub Fund など)。ダウンロードは 1,400 万超、GitHub スターは 41,000 超。AWS の Agent SDK に独占のメモリプロバイダとして採用された。目指すのは「AI エージェントのメモリ層」。— [mem0 Series A](https://mem0.ai/series-a), [PR Newswire](https://www.prnewswire.com/news-releases/mem0-raises-24m-series-a-to-build-memory-layer-for-ai-agents-302597157.html)
- Supermemory はシード 260 万ドル(TechCrunch。創業者は 300 万ドルと発表)を調達した。Jeff Dean や Cloudflare の Dane Knecht らが出資している(2025-10)。— [TechCrunch](https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory/)
- HN では、ChatGPT/Claude/Cursor/Gemini で 1 つのメモリを共有する製品の Show HN が多数出ている(NestDaddy Memory、GreatArrow.ai〈2026-08〉、In Memoria、MCP Memory など)。利用規模や定着のデータは無い。— [HN Showcase NestDaddy](https://hnshowcase.com/post/50599108/nestdaddy-memory-one-memory-shared-by-chatgpt-claude-and-cur), [ClawdBytes GreatArrow](https://clawdbytes.com/article/2026-08-07-show-hn-greatarrowai-shared-memory-for-claude-chatgpt-gemini-and-cursor), [Show HN: In Memoria](https://news.ycombinator.com/item?id=45811381), [Show HN: MCP Memory Tool](https://news.ycombinator.com/item?id=44122916)
- Ask HN「AI のメモリを持ち歩けるか」では、独立した第三者のメモリ層を求める声と、統合が浅いことへの懐疑が並んでいる。— [HN](https://news.ycombinator.com/item?id=44798987)
- Stack Overflow 2025 開発者調査(回答 49,000 超)では、AI エージェントを使っている開発者は 31%、使う予定なしが 38%。エージェント利用者の 69% が生産性向上を実感している。「AI の出力の正確さを信頼しない」は 46%(前年は 31%)。— [Stack Overflow press](https://stackoverflow.co/company/press/archive/stack-overflow-2025-developer-survey/), [InfoWorld](https://www.infoworld.com/article/4031673/)
- 「同じことを何度も説明させられる」「プロンプトが散らばる」への不満を中心に、「Never repeat yourself across AI platforms」をうたう製品が複数ある(Plurality AI Context Flow、PrivacyPal Private Memory など)。ただしどれもベンダー側の宣伝である。— [Plurality](https://plurality.network/blogs/ai-long-term-memory-with-ai-context-flow/), [PrivacyPal](https://privacypal.ai/private-memory.html)

### 推論
- 需要の中心は「エージェントやアプリを作る開発者が、自分の製品にメモリを入れたい」という B2B インフラ需要で、mem0 と Zep はここで勝負している。「個人が自分のメモリを所有したい」という B2C 需要は、Show HN の数は多いのに目立った成功例が無い。供給過剰、需要は未検証の状態と言える。
- 複数の AI ツールを日常的に行き来するのは、主に開発者(Claude Code、Cursor、Codex、Gemini CLI など)。一般ユーザーは ChatGPT 1 本で済ませる人が多いと推測される(ここに定量的な裏付けは無い)。一般ユーザーにとって「中立性」の価値は小さく、「1 社でよい」と考えるのが合理的な行動になる。
- 「コンテキストエンジニアリング」の流行で、開発者が CLAUDE.md や AGENTS.md、Cursor rules などを手作業で管理する負担が増えた。この「ルールファイルの同期」は具体的で小さく、実在する痛みである(次の推論の根拠)。

### 未解決
- 開発者が複数の AI ツールを併用している割合を示す一次統計は見つからなかった(Stack Overflow 2025 のツール別利用率から推定は可能だが、未取得)。
- 「再説明に何分かかるか」を測った調査は見つからなかった。
- OpenMemory(mem0)や Basic Memory の実ユーザー数・アクティブ率は見つからなかった。

## Q3. 失敗例と教訓

### 要点
「人生を丸ごと記録する」系(Rewind/Limitless、Humane)と「個人がデータを所有する」系(Solid)は、どちらも商業的に成立しなかった。前者はハードウェアとプライバシー、後者は使い勝手と需要の弱さが原因だった。個人コンテキストサーバーは両方の要素を持っている。

### 出典つきの事実
- Limitless(旧 Rewind)は 2025-12-05 に Meta に買収された。Pendant の販売は終了し、チームは Reality Labs のウェアラブル部門に移った。Rewind のデスクトップアプリと録音機能も段階的に終了する。既存ユーザーには、新しいプライバシー規約に同意するか、データを書き出して削除するかが求められた。— [TechCrunch](https://www.techcrunch.com/2025/12/05/meta-acquires-ai-device-startup-limitless/), [9to5Mac](https://9to5mac.com/2025/12/05/rewind-limitless-meta-acquisition/), [Neowin](https://www.neowin.net/news/meta-acquires-ai-startup-limitless-ending-sales-of-its-popular-pendant-wearable)
- Sacra は、AI ペンダントの体験は今後メガネ型に吸収されると分析している。— [Sacra](https://sacra.com/research/why-meta-bought-limitless/)
- Humane は 2.3 億ドル超を調達したが、2025 年 2 月に HP が資産を 1.16 億ドルで買い取り、AI Pin は停止された。発売後の数か月は返品数が販売数を上回り、充電ケースの発火リスクもあった。— [TechCrunch](https://techcrunch.com/2025/02/18/humanes-ai-pin-is-dead-as-hp-buys-startups-assets-for-116m), [Fortune](https://fortune.com/2025/02/19/hp-humane-deal-ai-pin-shutting-down/)
- Solid/Inrupt は 3,000 万ドルを調達した。利用状況は公開されておらず、「試した人は問題に当たって定着しなかった」(W3C メーリングリスト、2024-10)。主な採用はベルギー・フランダース政府など政府や企業。「個人情報の保存と、個人データの管理を結びつけた」という設計への批判がある。— [W3C list](https://lists.w3.org/Archives/Public/public-swicg/2024Oct/0028.html), [Wikipedia Solid](https://en.wikipedia.org/wiki/Solid_(web_decentralization_project)), [Fast Company](https://www.fastcompany.com/90807852/tim-berners-lee-inrupt-solid-pods)
- Berkeley の学生プロジェクトは、Solid の課題を「使い勝手の悪さ、技術者向けの利用者層、遅い普及」とまとめている。— [Berkeley iSchool](https://www.ischool.berkeley.edu/sites/default/files/sproject_attachments/final_presentation_1_3.pdf)

### 推論
- Rewind の教訓: 「全部記録して検索できる」のは技術的には可能だが、毎日使われる理由にならなかった。最後はより大きなプラットフォーム(Meta)に吸収された。個人コンテキストサーバーも「全部集める」を売りにすると同じ道をたどるおそれが高い。
- Solid の教訓: 「データを所有したい」という理念はあっても、一般ユーザーは自分ではサーバーを運用しない。採用されるのは政府や企業が配布する場合に限られた。所有権は買われる理由にならず、利便性だけが買われる。
- 「ストレージ」と「制御」を切り離せ、という Solid 批判は重要である。データの置き場所を変えることより、アクセス権(どの AI に何を見せるか)を仲介するブローカー機能のほうに価値がある可能性がある。

### 未解決
- 個人向け AI のうち、ほかの撤退・転換例(Mem.ai、Personal.ai、Pi/Inflection など)の最新状況は、今回は調べていない。

## Q4. 似たツールで成立しているビジネスモデル

### 要点
成立しているのは、無料のローカル版に小さな課金(同期など)を乗せるモデル(Obsidian、年商は推定数百万ドル規模)と、開発者向けの API/SaaS(mem0、Zep)の 2 つ。個人向けメモリ単体での高い月額は実績が見えない。mem0 も新規向けの段階的プランをやめ、「無料+個別見積もり」に移っており、企業向けの大口契約に寄せていると読める。

### 出典つきの事実
- Obsidian は外部資本なし、従業員は約 18 人(推定)。2025 年の売上は推定 200 万ドル(Latka)、別の推定では 200〜500 万ドル ARR。本体は無料で、Sync(約 4 ドル/月、年払い)、Publish、商用ライセンスで収益を得ている。— [Latka](https://getlatka.com/companies/obsidian.md/team), [everydev](https://www.everydev.ai/developers/obsidian), [Obsidian pricing](https://obsidian.md/pricing)(いずれも第三者の推定値)
- mem0 は、新規アカウント向けの Starter/Growth/Pro プランの販売を止め、Free と Custom の 2 本にしたと報じられている(旧価格は 19、79、250 ドル/月)。— [activepieces](https://www.activepieces.com/blog/mem0-pricing-plans-limits-and-what-you-pay-2026.md), [mem0 pricing](https://mem0.ai/pricing)
- Zep は無料枠のほか、有料プランが 125 ドル/月から。Supermemory は無料で、毎月 5 ドル分のクレジットが付く従量課金。— [startupik](https://startupik.com/ai-agent-memory-pricing/), [Supermemory pricing](https://supermemory.ai/pricing)

### 推論
- 個人向けで払ってもらえる上限は Obsidian Sync 程度(月 4〜10 ドル)と見るのが妥当。全メールや全ファイルを預かる重さに見合う収益にはなりにくい。
- 現実に払うのは次の 3 者。(a) 開発者・スタートアップ(API の従量課金)、(b) 企業。「社員一人ひとりのコンテキストを社内に置き、使う AI ベンダーは自由に選ぶ」需要で、日本ではオンプレミス要件と相性がよい、(c) 規制業種の専門職(士業・医療・金融)。
- Fess/Fione の既存の顧客基盤(社内検索のオンプレミス導入)は (b) の入口として最も現実的である。

### 未解決
- mem0、Supermemory、Zep の実際の売上(ARR)は公開されていない。
- Basic Memory などのオープンソース系個人メモリの収益化事例は見つからなかった。

## Q5. 第三者にすべてを預ける信頼と、セルフホストの現実

### 要点
セルフホストの熱心な層は存在するが、規模は数千人単位のニッチである。しかも「全データを 1 か所に集めて AI につなぐ」構成は、プロンプトインジェクションの「致命的な三要素(lethal trifecta)」をそのまま組み立てることになる。「強固なセキュリティ」は差別化要因である前に、生き残るための最低条件になる。

### 出典つきの事実
- selfh.st の 2025 年セルフホストユーザー調査は回答 4,000 超。Linux が 8 割超、Docker が約 9 割で、技術者が中心。— [selfh.st 2025 results](https://selfh.st/survey/2025-results/), [Linuxiac](https://linuxiac.com/self-hosters-confirm-it-again-linux-dominates-the-homelab-os-space/)
- Simon Willison の「lethal trifecta」(2025-08): 私的データへのアクセス、信頼できないコンテンツへの露出、外部への送信手段。この 3 つがそろうと、間接プロンプトインジェクションで情報を抜き取れる。GitHub MCP では、非公開リポジトリや給与情報が漏れた実証例がある。— [Simon Willison](https://simonwillison.net/2025/Aug/9/bay-area-ai/), [UpGuard](https://www.upguard.com/blog/ai-github-agents-issue-leaked-private-repos)
- MCP クライアント 7 種に 4 種類のツールポイズニング攻撃を試した研究では、ほとんどのクライアントで重大な問題が見つかった。— [arXiv 2603.22489](https://arxiv.org/html/2603.22489v1)
- 日本: ITR/JIPDEC の「企業 IT 利活用動向調査 2025」(1,110 社)では、生成 AI を全社で使う企業の最大の懸念は「機密情報が入力され外部に漏れること」で 59.9%。総務省系の調査でも、日本は「情報漏洩などのセキュリティリスク」が 46.4% で最多となり、米国(36.9%)やドイツ(31.7%)より高かった。— [@IT ITR 調査](https://atmarkit.itmedia.co.jp/ait/articles/2503/17/news068.html), [dxmagazine](https://dxmagazine.jp/news/20261209947074/)(総務省の原典は未確認)

### 推論
- 「個人が自宅サーバーを立てる」前提の B2C は、市場が数千〜数万人規模で頭打ちになる。
- メール、チャット、ファイルの全部を 1 つの MCP サーバーで複数の AI に公開すると、どれか 1 つのクライアントがプロンプトインジェクションを受けただけで全データが漏れうる。逆に言えば、AI クライアントごとに見せる範囲を絞る、出力を検査する、外部送信を遮断する、監査ログを残す、といった「決定論的なブローカー」を作れれば、それは本物の差別化になる。
- 日本企業の情報漏洩への懸念の強さは、「社外 SaaS のメモリ(ChatGPT/Copilot)にデータを置きたくない」という需要の根拠になる。ただし、その不安は「AI を使わない」という選択にもつながりやすい。

### 未解決
- メモリポイズニング(記憶の汚染)を MCP 経由で実際に攻撃した実証研究は、今回見つからなかった。
- 一般ユーザーのうち「AI 企業にメールを全部預けてよい」と答える割合の調査は見つからなかった。

## Q6. 価値の定量化(1 人あたり何秒/分を節約できるか)

### 要点
よく引かれる「情報検索に 1 日 1.8 時間(McKinsey)」「2.5 時間(IDC)」は、出典が弱いか孫引きである。ピッチの根拠には使わないほうがよい。「AI に文脈を再説明する時間」を測った調査は見当たらない。節約時間は自前で計測して示すしかない。

### 出典つきの事実
- 「McKinsey の 1.8 時間/日」は、McKinsey の元レポートにその数字が無いという監査がある。元レポートの記述は「労働時間の 19%」。IDC の 2.5 時間/日は 2001 年のレポートが出典で、サンプル数も方法も示されていない。— [ainora.lt 監査記事](https://ainora.lt/blog/hours-wasted-searching-for-information-studies)(単一ブログの監査なので注意)
- IDC の数字は「知識労働者は 1 日約 2.5 時間(労働時間の約 30%)を情報探しに使う」として広く引用されている。— [cottrillresearch](https://cottrillresearch.com/various-survey-statistics-workers-spend-too-much-time-searching-for-information/)
- エージェント利用者の 70% が「開発作業にかかる時間が減った」と答えている(Stack Overflow 2025)。— [devops.com](https://devops.com/stack-overflow-survey-shows-ai-adoption-for-devs/)

### 推論(試算。出典の無い仮定を含む)
- 仮定: 複数の AI ツールを使う開発者が、1 日に 5〜10 回、新しいセッションで前提(プロジェクト構成、好み、過去の決定)を説明し直し、1 回に 30〜90 秒かかるとする。すると 1 日あたり 2.5〜15 分の損失になる。仮に半分を削れれば、1 日 1〜7 分の節約になる。「1 人 1 秒」という目標はこの範囲に軽く収まるが、根拠は自前の計測で示す必要がある。
- 一般ユーザーは AI を 1 社しか使わないことが多く、その社のネイティブメモリで再説明のコストはすでに減っている。中立サーバーが上乗せできる価値は小さい(秒単位)。
- 「社会全体で 1 秒」を狙うなら、個人が導入する製品より、企業が配る基盤(社員全員に自動で適用される)のほうが届く人数が桁違いに多い。

### 未解決
- 「AI への再説明時間」や「AI セッション間で文脈が失われる頻度」を測った一次調査。
- メモリ機能のオン・オフでタスク完了時間がどう変わるかを示す A/B 実験データ。

## Q7. 反論を受けても生き残るウェッジ(足がかり)と、守れる差別化要因

### 要点
「一般個人向けの、何でも入る個人コンテキストサーバー」は、大手への吸収、需要の弱さ、セルフホストの壁、セキュリティの 4 方向から否定される。生き残る可能性があるのは次の 2 つ。(1) 複数の AI コーディングエージェントを使う開発者向けの、小さく具体的な「コンテキスト同期・ブローカー」。(2) 日本企業向けの「社員ごとのコンテキストを社内に置き、AI ベンダーを自由に選べる基盤」。(2) は Fess の既存資産(クローラー、権限つき検索、オンプレミス実績)を直接生かせる。

### 出典つきの事実(根拠)
- 大手のメモリは自社内で閉じており、相互の import/export は非対称。標準も存在しない。— [DEV Community](https://dev.to/stantyan/i-tested-7-ai-memory-products-for-portability-all-7-lock-you-in-31pm)
- Google Personal Intelligence は Workspace(企業)を対象外としている(2026-01 時点)。— [Google blog](https://blog.google/innovation-and-ai/products/gemini-app/personal-intelligence/?hl=fr)
- Copilot Memory は Purview の保持ポリシーや監査ログの対象外という報告があり、ガバナンス上の空白がある。— [memx.app](https://memx.app/blog/ai-memory-wars-who-owns-your-memory/)(未検証)
- 日本企業は生成 AI による情報漏洩への懸念が他国より強い。— [dxmagazine](https://dxmagazine.jp/news/20261209947074/), [@IT](https://atmarkit.itmedia.co.jp/ait/articles/2503/17/news068.html)
- MCP の安全性(ツールポイズニング、lethal trifecta)は未解決の課題である。— [arXiv](https://arxiv.org/html/2603.22489v1), [Simon Willison](https://simonwillison.net/2025/Aug/9/bay-area-ai/)

### 推論(ウェッジの評価)
| セグメント | 生き残る理由 | 反論 |
|---|---|---|
| 一般の個人(B2C、セルフホスト) | 理念(所有権)は魅力的 | Solid/Rewind 型の失敗。払ってもらえるのは月 4〜10 ドル程度。セルフホスト層は数千人規模。大手が Gmail/Photos を直接つなぐ |
| 複数の AI コーディングエージェントを使う開発者 | 痛みが具体的(ルール・決定・規約の再説明)。MCP 対応クライアントが多く、ツールの乗り換えも頻繁 | 無料 OSS が乱立していてコモディティ化しやすい。各 IDE がネイティブメモリを強化中。収益化は Obsidian 並みが上限 |
| 日本企業(社員ごとのコンテキストをオンプレミスで、BYO-AI) | 情報漏洩への懸念、ベンダー中立(Claude/ChatGPT/Gemini を併用・切り替え)、監査とアクセス制御、日本語検索の品質、Fess の導入実績 | 「個人」ではなく「業務の文脈」になる。Microsoft 365 Copilot と Graph が最大の競合。日本企業の調達は遅い |
| 規制業種の専門職(士業・医療) | 守秘義務。ローカル完結の需要 | 市場が小さく、IT 体制が弱い。導入支援のコストが高い |

- 守れる差別化要因として有力な順:
  1. セキュリティブローカーとしての設計。AI クライアントごとの範囲制御、外部送信の遮断、監査、出力の検査。大手は自社クライアントのことしか考えないので、中立な立場でしか作れない。
  2. オンプレミスと権限連携(AD/LDAP/SAML、文書の ACL)。Fess がすでに持っている。
  3. 日本語の検索品質と、日本の業務文書(PDF、Office、各種グループウェア)への対応。
  4. 標準への寄与(メモリ形式の仕様、MCP への提案)。単独の実装は「方言」にすぎないという指摘があるので、標準化を主導できれば長期的な堀になる。ただし実現は不確実。
- 「中立性」そのものは堀にならない。大手が MCP クライアントであり続けるかぎり中立サーバーは使えるが、大手には中立サーバーを優遇する理由が無い。
- 推奨する進め方(仮説): 「個人の全人生を集めるサーバー」を最初の製品にしない。まず (a) 開発者向けの小さな OSS 製品(複数エージェントでのコンテキスト同期と安全な MCP ゲートウェイ)を出して計測データと評判を集め、並行して (b) Fess の顧客に「社員コンテキストのブローカー」として PoC を提案する。2 段構えにする。

### 未解決
- 日本企業で、複数の LLM ベンダーを併用している割合のデータ。
- Microsoft 365 Copilot と Graph コネクタの日本での普及率。
- 開発者向けの OSS メモリ(Basic Memory、OpenMemory など)の継続利用率。
