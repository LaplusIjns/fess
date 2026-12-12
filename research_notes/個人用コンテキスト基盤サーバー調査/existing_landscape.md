# 既存ランドスケープ調査: パーソナルコンテキストサーバー / パーソナルメモリーレイヤー (2026-12-12時点)

> 注意: 調査は約20回の検索・取得に限定した。出典の多くはベンダーブログや比較サイト(利害関係あり)で、一次情報(公式docs・GitHub)を直接確認できていない項目は明記した。GitHubスター数は2026年8〜11月時点のスナップショット。

## Q1. メモリーレイヤー製品/OSS: 複数クライアントから使えるリモートMCP + 適切なOAuthを提供しているのはどれか

### Takeaway
「ホスト型リモートMCP + OAuth」は Mem0 (mcp.mem0.ai)、Supermemory、Mnemoverse、Plurality などSaaSが提供済み。一方セルフホストOSSの主流 (claude-mem, MemPalace, agentmemory, Basic Memory, 公式server-memory) はローカルstdio中心で、リモート+OAuthを備えたセルフホストOSSは小規模プロジェクト (Pepe/personal-context-layer, MemHeaven, mcp-memory-service, Hindsight) にとどまる。いずれも「メモリ書き込み」が中心で、メール・ファイル・チャット履歴などの大規模ソース取り込みと検索品質は弱い。

### Cited Findings
**Mem0 / OpenMemory**
- Mem0: 2024年1月ローンチ (YC)。2025-10-28に計$24M調達 (seed $3.9M + Series A $20M, Basis Set Ventures主導, Peak XV, GitHub Fund等) — [TechCrunch](https://techcrunch.com/2025/10/28/mem0-raises-24m-from-yc-peak-xv-and-basis-set-to-build-the-memory-layer-for-ai-apps), [Mem0](https://mem0.ai/series-a)
- ホスト型MCPは https://mcp.mem0.ai/mcp。Mem0アカウントに対するOAuth認証 (Claude Codeは初回ブラウザでサインイン)、APIキーのBearerでも可 — [contextbolt](https://contextbolt.com/blog/mem0-mcp/)
- ローカル版 OpenMemory MCP は2026年にアーカイブ/モノレポから削除 (2026年7月)。セルフホストはDocker+Postgresの Mem0 server に統合とする情報あり(出典間で表現差) — [contextbolt](https://contextbolt.com/blog/mem0-mcp/), [mnemoverse比較](https://mnemoverse.com/docs/library/memory-mcp-servers-compared)
- ライセンス Apache-2.0、umbrella repo 約62.8k stars (2026-08)。2026-11-18時点で料金ページはFree/Customのみ(以前はHobby $0/Starter $19) — [mnemoverse比較](https://mnemoverse.com/docs/library/memory-mcp-servers-compared)

**Supermemory**
- 2025-10-06 に$3M pre-seed (Susa Ventures主導、Google幹部らエンジェル)。創業者 Dhravya Shah (19歳) — [Supermemory blog](https://supermemory.ai/blog/supermemory-raises-3-million-and-building-the-best-memory-engine-for-llms), [TechCrunch](https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory/)
- Universal Memory MCP は2025-04-18にProduct Hunt登場。2026年1月のLaunch WeekでMCP 4 (ChatGPT/Claude/Windsurf等で共有) — [Product Hunt](https://www.producthunt.com/products/supermemory/launches), [Launch Week recap](https://supermemory.ai/blog/catch-up-with-our-unforgettable-launch-week.md)
- MIT、Bearer or OAuth、monorepo 約28.8k stars、Free(クレジット)/Pro $19/月、セルフホスト任意 — [mnemoverse比較](https://mnemoverse.com/docs/library/memory-mcp-servers-compared)
- Google Drive, Gmail, Notion, OneDrive, S3, Granola, GitHub, Webクローラーのコネクタを継続同期。VPC/データセンター/エアギャップ運用可、月$5クレジットの無料枠。旧 /v3 /v4 API は2026-12-31終了 — [Supermemory news](https://supermemory.ai/blog/tag/news)
- 2026年9月: 検索要約では「company brain と Nova を終了しMCP・プラグインは継続」とされるが、ニュース一覧では 2026-09-25「company brainをオープンソース化」・2026-09-10「An update to supermemory」とあり、終了の事実は一次確認できず(矛盾あり) — [Supermemory news](https://supermemory.ai/blog/tag/news)

**グラフ/エージェントメモリーOSS (主に開発者向けライブラリ)**
- Cognee: Apache-2.0, 約33.4k stars (2026-11-20)。Graphiti (Zep): Apache-2.0, 約33.0k stars、Zep本体はプロプライエタリ SaaS、Zep Community Editionは非推奨。Letta (旧MemGPT): Apache-2.0, 約25.5k stars, 開発は letta-code (3.7k) に移行、本体最終リリース2026年5月。Basic Memory: AGPL-3.0, 約4.6k stars — [kxdevelopers](https://kxdevelopers.com/blogs/best-ai-agent-memory-libraries-2026), [evermind](https://evermind.ai/blogs/best-open-source-agent-memory-frameworks-2026)
- Basic Memory: ローカルファースト(Markdown)、有料クラウド Team $15/seat/月, Business $30/seat — [mnemoverse比較](https://mnemoverse.com/docs/library/memory-mcp-servers-compared)

**2026年に急伸したローカル型 (主にコーディングエージェント向け)**
- claude-mem (Apache-2.0, ~90.1k stars, SQLite+Chroma, Pro $30/月), MemPalace (MIT, ~58.2k), agentmemory (Apache-2.0, ~26.8k), Engram (MIT, ~5.9k): いずれもローカル中心でリモートOAuthの記載なし — [mnemoverse比較](https://mnemoverse.com/docs/library/memory-mcp-servers-compared)
- 公式 server-memory (modelcontextprotocol): JSONL単一ファイル、単一ユーザー、ローカル — 同上
- Hindsight (Vectorize, MIT, ~19.3k): HTTP MCP エンドポイントは「デフォルト無認証」。Memori (~15.7k): ホスト版はヘッダーAPIキー(非OAuth)。mcp-memory-service (Apache-2.0, ~2.1k): REST + OAuth言及 — 同上
- Mnemoverse: エンジンはプロプライエタリ、リモートOAuthあり、Pro $29/月、セルフホストはEnterprise契約のみ(比較記事の発行元自身) — 同上

**セルフホスト型リモートMCP (小規模)**
- Pepe (kuehlpaul/personal-context-layer): MIT, Cloudflare Workers上のセルフホスト型リモートMCP。OAuth 2.1 (DCR + CIMD)、個人Bearerトークン、D1/KV/Vectorize。「すべてのトークンは1アカウントに束縛」だが、クライアント別・ツール別のスコープは記載なし。取り込みはMCP経由のエージェント書き込みのみ。0 stars — [GitHub](https://github.com/kuehlpaul/personal-context-layer)
- OneSelf (認証付きStreamable HTTP), MemHeaven (Cloudflare Worker + OAuth), Bastra Recall (Obsidian vault裏付け), Plurality Open Context MCP (OAuth, ホスト型), Unabyss (ホスト型) などが一覧に存在(成熟度未確認) — [awesome-mcp-servers-5](https://github.com/hermanekt/awesome-mcp-servers-5), [unabyss](https://unabyss.com/blog/load-personal-context-via-mcp), [plurality](https://plurality.network/blogs/connect-ai-context-flow-anywhere-using-mcp-servers/)

**ライフログ/デスクトップ系**
- Limitless (旧Rewind): 2025-12-05にMetaが買収(金額非公開)。ペンダント販売停止、既存ユーザーは最低1年サポート+Unlimited無料、Rewindアプリとデスクトップ/Web録音は終了、データはエクスポート/削除可 — [TechCrunch](https://www.techcrunch.com/2025/12/05/meta-acquires-ai-device-startup-limitless/), [Engadget](https://www.engadget.com/ai/metas-latest-acquisition-suggests-hardware-plans-beyond-glasses-and-headsets-212930339.html)
- Screenpipe: 画面・音声のローカル記録、YC S26、~22.3k stars、2026年7月にMCP対応(Claude/Codex)で再ローンチ、ライセンス変更あり — [explainx](https://www.explainx.ai/blog/screenpipe-yc-s26-local-work-memory-agents-july-2026), [mcprepository](https://mcprepository.com/screenpipe/screenpipe)
- Khoj: クラウド版 app.khoj.dev は2026-04-15終了、AGPL-3.0セルフホストのみ(wiki出典、要検証) — [Miraheze wiki](https://ai.miraheze.org/wiki/Khoj)
- Pieces: 永続無料枠を廃止しカード登録トライアルへ、15+クライアントへのMCP設定(ベンダー寄り比較ブログ、要注意) — [luci.memories.ai](https://luci.memories.ai/blog/best-memory-layer-for-ai-coding-agents-2026)

### Inferences
- 市場は「(a) 開発者向けメモリーAPI (Mem0/Zep/Letta/Cognee)」「(b) コーディングエージェント用ローカルメモリー (claude-mem等)」「(c) コンシューマ向けホスト型ユニバーサルメモリー (Supermemory/Plurality等)」に分かれ、個人が所有する“データソース横断の検索基盤 + メモリー”をセルフホストでリモート公開するプロダクトは主流になっていない。
- Mem0がOpenMemory(ローカル)を捨ててホストMCPに寄せたことは、ベンダーにとってセルフホスト個人向けは収益化しにくいことの示唆。

### Gaps
- Granola, Personal.ai, Letta の資金調達・MCP対応の最新状況は今回確認できず。
- Obsidian/Notion/Google Drive の各MCPサーバー(公式/非公式)の詳細は未調査。Notion/Google等は公式リモートMCPを提供している可能性が高いが一次確認なし。

## Q2. プラットフォーム内蔵メモリー: ベンダー間でポータブルか、インポート/エクスポート標準はあるか

### Takeaway
各社ともメモリー・個人コンテキストを強化したが、移行は「プロンプトで書き出してペースト」型の一方向・一回限りスナップショットにとどまり、標準フォーマットや継続同期は存在しない。

### Cited Findings
- Claude: 2026年3月にメモリーインポート(ChatGPTでプロンプト→Claudeに貼り付け、実験的表示)。他社チャット履歴は取り込めない。エクスポートはあるが再インポート不可との指摘。ChatGPT側にメモリーインポートなし — [secondbrainmemory](https://secondbrainmemory.com/transfer-chatgpt-memory-to-claude/), [maximem](https://www.maximem.ai/blog/move-chatgpt-memory-to-claude), [medium](https://medium.com/@adi_leviim/can-you-take-your-ai-memory-with-you-52e882e94321), [memoryx](https://memoryx.cc/blog/export-chatgpt-memories/)
- Claudeのインポート開始時期は3月説と5月説で食い違い — [surff](https://surff.io/blog/ai-memory-compared-what-chatgpt-claude-gemini-and-copilot-actually-remember-about-you), [remyndai](https://remyndai.com/blog/ai-memory-chatgpt-claude-gemini-compared/)
- Claude: 2026年3月にメモリーを無料プランへ拡大(単一報道)。リモートMCPのカスタムコネクタは Free〜Enterprise で利用可(Freeは1個まで)、Anthropicクラウドから接続 — [Claude Help: connectors](https://support.claude.com/en/articles/11176164-use-connectors), [Claude docs remote MCP](https://www.claude.com/docs/connectors/custom/remote-mcp)
- Claudeのコネクタディレクトリには第三者メモリー(MCP Memory, Vertiso Memory)が掲載 — [claude.com/connectors/mcp-memory](https://claude.com/connectors/mcp-memory), [Vertiso Memory](https://claude.com/connectors/vertiso-memory)
- ChatGPT: 2026年6月に米国Plus/Proで「改良メモリー」(要約ベース)、背景処理「dreaming」報道、Gmail/Calendar等のコネクタ、回答根拠を示すMemory Sourcesビュー。OpenAIはカスタムGPTを2026-12-11に廃止 — [remyndai](https://remyndai.com/blog/ai-memory-chatgpt-claude-gemini-compared/), [surff](https://surff.io/blog/ai-memory-compared-what-chatgpt-claude-gemini-and-copilot-actually-remember-about-you), [incredible](https://www.incredible.one/blog/transfer-chatgpt-memory)
- Gemini: 「Personal Intelligence」を2026-01-14に米国有料ユーザーから提供、Gmail/Photos/Calendarと深く連携。2026年3月にChatGPT/Claude履歴のインポート機能(EEA/UK/スイスでは不可との情報) — [plurality](https://plurality.network/blogs/chatgpt-vs-claude-vs-gemini-memory/), [aimagicx](https://www.aimagicx.com/blog/universal-ai-memory-extensions-cross-platform-2026)
- Microsoft Copilot: コンシューマ版は「Personalization and memory」デフォルトON、M365の業務コンテキストはテナント単位・管理者管理、他AIのチャット履歴は自動インポート不可 — [incredible](https://www.incredible.one/blog/transfer-chatgpt-memory), [surff](https://surff.io/blog/ai-memory-compared-what-chatgpt-claude-gemini-and-copilot-actually-remember-about-you)
- Apple: WWDC 2026 (6/8) でGeminiベースの新Siri発表、端末上のメッセージ/メール/写真/ファイルを個人コンテキストとして利用、オンデバイス+Private Cloud Compute。iOS 27で秋提供(EU・中国は当初対象外)。MacStoriesは個人コンテキスト質問で失敗多発と報告 — [The Next Web](https://thenextweb.com/news/apple-wwdc-2026-siri-ai-gemini-ios-27), [the-decoder](https://the-decoder.com/apple-brings-a-fully-revamped-siri-built-on-googles-gemini-but-not-to-the-eu/), [PhoneArena](https://www.phonearena.com/news/siris-biggest-change-in-a-decade-is-here-narrowing-the-gap-on-gemini_id183192)

### Inferences
- 各社は個人コンテキストを自社エコシステム(Google=Gmail/Photos、Apple=端末、Microsoft=M365)へのロックインの源泉として扱っており、ベンダー中立なメモリー標準を自発的に作るインセンティブは薄い。MCPは「外部コンテキストを各クライアントに差し込む」事実上唯一の共通経路。
- Supermemoryが「ChatGPTのメモリーを解析しプラグイン化」(2026-11-25)しているように、サードパーティが逆方向から橋渡しする構図。

### Gaps
- Microsoft Recall の2026年最新状況、ChatGPT のMCP(Developer Mode/Apps)でのリモートMCP OAuth対応の正確な仕様は一次資料未確認。
- メモリーの標準フォーマット(例: W3C等)に関する確立した提案は見つからず(Solid系の草案のみ, Q5参照)。

## Q3. MCPゲートウェイ/アグリゲーター/ハブは統合パーソナルコンテキストハブとして機能するか

### Takeaway
ゲートウェイは「ツール呼び出しの集約・認証代行・監査」を担うが、個人データの取り込み・インデックス・メモリー保持は行わないため、コンテキストハブではなく「配管」に過ぎない。

### Cited Findings
- Docker MCP Gateway: OSS、各MCPサーバーを分離コンテナで実行、開発者・小規模向け、無料 — [StackOne](https://www.stackone.com/blog/best-mcp-gateways/), [Composio比較](https://composio.dev/content/best-mcp-gateway-for-developers)
- Microsoft MCP Gateway: OSS、Kubernetesネイティブのリバースプロキシ、Entra IDトークン・RBAC — [TrueFoundry](https://www.truefoundry.com/blog/best-mcp-gateways), [authsome](https://authsome.ai/blog/mcp-gateways-2026-compared)
- Cloudflare MCP server portals: Zero Trust顧客向けマネージド、単一ポータルURL、ツール呼び出しのログ — [tray.ai](https://tray.ai/blog/best-mcp-gateways/)
- Zapier MCP: 9,000+アプリ、1ツール呼び出し=2タスク消費。Composio: 1,500〜1,700+ツールキット、ユーザー単位OAuth管理。Pipedream MCP: 3,000+アプリ、個人利用無料 — [StackOne](https://www.stackone.com/blog/best-mcp-gateways/), [Composio比較](https://composio.dev/content/best-mcp-gateway-for-developers)
- MCP仕様 2026-07-28 版: クライアント登録はCIMD推奨・DCR非推奨化、`iss` (RFC 9207) 検証、資格情報のAS束縛、ステップアップ時のスコープ保持、ステートレスコア化・エンタープライズ認可 — [WorkOS](https://workos.com/blog/mcp-2026-spec-agent-authentication), [AAIF](https://aaif.io/blog/authorization-in-mcp-2026-07-28-clarifying-trust-relationships-for-agentic-systems), [MCP blog RC](https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/), [The Register](https://theregister.com/devops/2026/07/23/model-context-protocol-prepares-to-break-with-its-stateful-past/5276722)

### Inferences
- Zapier/Composio/Pipedreamは「SaaSを都度APIで叩く」ライブアクセス型で、横断検索インデックスや長期記憶はない。横断検索するにはLLMが各ツールを逐次呼ぶ必要があり、遅く不完全。
- 新仕様(CIMD, ステートレス)により、セルフホストのリモートMCPサーバーでも多クライアントOAuth対応のハードルは下がりつつある。

### Gaps
- Smithery の2026年時点のホスティング/認証機能は未確認。

## Q4. エンタープライズ類似品(Glean, Microsoft Graph/Copilot connectors, Rovo, Dust, Onyx)の個人版

### Takeaway
エンタープライズ検索/ナレッジ系は「組織テナント」前提で、個人向けエディションは確認できなかった。OSSのOnyx(旧Danswer)が最も近いが、チーム利用前提。

### Cited Findings
- Onyx (旧Danswer): 2023年創業、MIT(コア)、セルフホスト可、2025年3月に$10M seed (Khosla Ventures, First Round Capital共同リード, YC)、2025年に26k+ stars、「オープンソース版Glean」と称される — [TechCrunch](https://www.techcrunch.com/2025/03/12/why-onyx-thinks-its-open-source-solution-will-win-enterprise-search/), [GlobeNewswire](https://www.globenewswire.com/news-release/2025/03/12/3041638/0/en/Onyx-Raises-10M-To-Help-Teams-Find-Knowledge-Faster-with-Open-Source-AI-Agents.html)
- Microsoft 365 Copilot の業務コンテキストはテナント単位・管理者統制 — [surff](https://surff.io/blog/ai-memory-compared-what-chatgpt-claude-gemini-and-copilot-actually-remember-about-you)

### Inferences
- Fess自体もこの「エンタープライズ検索」側に位置し、クローラ・コネクタ・権限付き検索という資産は、個人向けコンテキスト基盤で弱い「ソース取り込み+検索品質」の部分を直接埋めうる。

### Gaps
- Glean, Atlassian Rovo, Dust の個人プラン有無、OnyxのMCPサーバー対応・2026年の状況は今回の検索で確認できず。

## Q5. 「personal context server / personal data server / context engine」を明示するプロジェクト、Solid等のPDS+AI

### Takeaway
Solid/Inruptが「データ主権 + エージェントへの細粒度権限」をMCPで具体化しており、思想的には最も近い。ただし企業向け製品で、個人がセルフホストして日常のAIクライアントに繋ぐ形ではない。

### Cited Findings
- Inrupt ESS の MCP Service: Solidのデータアクセス要求・リソース読み取りをMCPツールとして公開、MCP 2026-07-28版のみ対応、OAuth 2.0保護リソース、読み取りの監査ログ(任意) — [Inrupt docs](https://docs.inrupt.com/ess/services/service-mcp)
- Inruptは「現在のMCP認証はAIエージェントを本人と同一視し全権限を与える」と批判、特定フォルダ単位に制限できるとする。Agentic Wallets製品も提示 — [Inrupt blog](https://www.inrupt.com/blog/why-were-excited-about-solid-and-mcp), [Agentic Wallets](https://inrupt.com/wallets/agentic-wallets)
- Agent Data Pod 仕様 v0.2.0 (草案): エージェントのメモリー/状態をSolid Podに保存する規約、2026年2月W3C AI Agent Protocol CGに提出 — [Agent Data Pod Spec](https://awkronos.github.io/web/spec.html)
- Tim Berners-Lee が Solid Pod上のデータを使うAIアシスタント「Charlie」を記述 — [W3C DesignIssues](https://www.w3.org/DesignIssues/Works.html)
- Pepe (personal-context-layer) は自らを「user-owned context」のセルフホストリモートMCPと説明 — [GitHub](https://github.com/kuehlpaul/personal-context-layer)

### Inferences
- 「personal context server」という呼称は小規模OSSで使われ始めているが、確立したカテゴリリーダーは不在。

### Gaps
- Bluesky/AT ProtocolのPDS(Personal Data Server)をAIコンテキストに使う試みは未調査。

## Q6. 2026年後半の状況(ローンチ・買収・終了)とギャップ分析

### Takeaway
2025年末〜2026年は「大手の内蔵メモリー強化」「ライフログ系の買収/撤退」「OSSローカルメモリーの爆発的普及」「MCP認証仕様の成熟」が同時進行。しかし“セルフホスト + マルチクライアントのリモートMCP + 強い認証 + クライアント別権限 + 多ソース取り込み + メモリー書き戻し + 監査”を一体で提供するものは見当たらない。

### Cited Findings (主な出来事の時系列)
- 2025-10-06 Supermemory $3M / 2025-10-28 Mem0 $24M — [TechCrunch](https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory/), [TechCrunch](https://techcrunch.com/2025/10/28/mem0-raises-24m-from-yc-peak-xv-and-basis-set-to-build-the-memory-layer-for-ai-apps)
- 2025-12-05 Meta が Limitless(旧Rewind)買収、Rewind終了 — [TechCrunch](https://www.techcrunch.com/2025/12/05/meta-acquires-ai-device-startup-limitless/)
- 2026-01-14 Gemini Personal Intelligence — [plurality](https://plurality.network/blogs/chatgpt-vs-claude-vs-gemini-memory/)
- 2026-03 Claudeメモリーインポート・無料枠メモリー、Geminiの履歴インポート — [secondbrainmemory](https://secondbrainmemory.com/transfer-chatgpt-memory-to-claude/)
- 2026-04-15 Khoj クラウド終了(要検証) — [Miraheze wiki](https://ai.miraheze.org/wiki/Khoj)
- 2026-06 新Siri(Gemini)発表、ChatGPTメモリー刷新 — [The Next Web](https://thenextweb.com/news/apple-wwdc-2026-siri-ai-gemini-ios-27)
- 2026-07 OpenMemory削除、Screenpipe MCP再ローンチ、MCP 2026-07-28仕様 — [mnemoverse比較](https://mnemoverse.com/docs/library/memory-mcp-servers-compared), [explainx](https://www.explainx.ai/blog/screenpipe-yc-s26-local-work-memory-agents-july-2026), [MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/)
- 2026-12-11 OpenAI カスタムGPT廃止 — [maximem](https://www.maximem.ai/blog/move-chatgpt-memory-to-claude)

### ギャップ分析(既存品の評価に基づく推論)
| 要件 | 現状の最良例 | ギャップ |
|---|---|---|
| セルフホスト | claude-mem, MemPalace, Basic Memory, Onyx, Khoj | ローカルstdio中心、リモート公開・OAuthが弱い(Hindsightは既定無認証) |
| マルチクライアント・リモートMCP + OAuth | Mem0/Supermemory(ホスト型), Pepe(Cloudflare依存・0 stars) | 自己所有インフラで成熟したものがない |
| クライアント別権限スコープ(例: Cursorはプロジェクト知識のみ、ChatGPTはメール不可) | Inrupt(企業向け)が思想を提示 | 個人向けで実装例なし。Pepeも「全エージェントが同じ書き込みツール」 |
| 多ソース取り込み(メール/ファイル/チャット/Drive/Notion)+高品質検索 | Supermemory(コネクタ同期, SaaS), Onyx(企業向け) | 個人セルフホストでのクローラ+ハイブリッド検索+ACLが空白 |
| メモリー書き戻し(remember/supersede) | Mem0, Supermemory, Pepe, Basic Memory | ソース文書と記憶の統合モデル(出典リンク、矛盾解消)が弱い |
| 監査ログ・可視化 | Cloudflare portals(呼び出しログ), Inrupt(読み取り監査) | 個人が「どのAIが何を読んだか」を確認できるUIが一般的でない |
| ポータビリティ/標準 | なし(手動コピペ型) | エクスポート形式・同期プロトコル未標準化 |

### Inferences
- 差別化余地は「Fess的なクローラ/コネクタ + OpenSearchのハイブリッド検索 + ACL」を個人用に転用し、MCP 2026-07-28準拠のOAuth(CIMD)・クライアント別スコープ・監査ログ・メモリー書き戻しを組み合わせる点。メモリー単体(Mem0/Supermemory)とも、ゲートウェイ(Composio/Zapier)とも重ならない。
- 競合リスク: Supermemoryはコネクタ同期+セルフホスト(VPC/エアギャップ)を謳い最も近い。claude-mem/MemPalaceのような急伸OSSがリモート化する可能性もある。

### Gaps
- 各プロジェクトのGitHub最終コミット日・現在のスター数は直接未確認(比較記事経由)。
- 個人ユーザー数・売上などのトラクション数値はほぼ入手できず。
- Hacker News/Reddit上のユーザー議論は今回未調査。
