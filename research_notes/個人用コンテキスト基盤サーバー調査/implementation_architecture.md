# 個人用コンテキスト基盤サーバー：実装アーキテクチャ・技術選定調査（2026-12-12時点）

> 調査範囲: MCPプロトコル実務、リトリーバル設計、メモリ管理、ストレージ/ランタイム、デプロイ、コンテキスト経済性、MVP。セキュリティは別担当のため対象外（認証はプロトコル仕様上の要点のみ記載）。
> 注意: 本調査はツール呼び出し約15回の制約下で実施。一次情報で確認できた事実のみ「Cited Findings」に記載し、それ以外の設計知見は「Inferences」（推論・経験則）として明示的に区別した。

## Q1. MCPプロトコルの実務（2026年末時点）：トランスポート、プリミティブ、クライアント対応状況、制限、SDK

### Takeaway
最新仕様は **2026-07-28 版**で、Streamable HTTPから**セッションと initialize ハンドシェイクが削除されステートレス化**、Sampling/Roots/Loggingは**非推奨**、サーバー→クライアント要求は「Multi Round-Trip Requests (MRTR)」に置換された。したがって個人コンテキストサーバーは「**ステートレスHTTP + tools中心（search/fetch/remember系）+ OAuth（CIMD優先）**」で設計するのが最も将来性が高く、resources/prompts/sampling/elicitation への依存は避けるべき。

### Cited Findings
**仕様の変遷（2025-11-25 → 2026-07-28）**
- 2025-11-25版で追加：Tasks（実験的、ポーリングと遅延結果取得 SEP-1686）、URLモードelicitation（SEP-1036、OAuth等をブラウザで行う）、elicitationスキーマのデフォルト値（SEP-1034）、Streamable HTTPで不正Originヘッダに403必須（PR #1439）、JSON Schema 2020-12がデフォルト方言 — [MCP changelog 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/changelog) / [WorkOS解説](https://workos.com/blog/mcp-2025-11-25-spec-update)
- 2026-07-28版の主要変更 — [MCP changelog 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/changelog):
  - Streamable HTTPから**プロトコルレベルのセッションと `Mcp-Session-Id` ヘッダを削除**。`tools/list` 等は接続ごとに変化しない。状態が必要ならサーバー発行のハンドルを通常のツール引数で渡す（SEP-2567）
  - **initialize/initialized ハンドシェイク削除**。各リクエストの `_meta` にプロトコルバージョンとクライアント能力を載せる（SEP-2575）
  - サーバーは `server/discover` RPC を**必須実装**（SEP-2575）
  - HTTP GETエンドポイントと `resources/subscribe` を `subscriptions/listen`（単一の長寿命POSTレスポンスストリーム）に置換
  - `ping`、`logging/setLevel` 削除
  - Tasks はコアから公式拡張 `io.modelcontextprotocol/tasks` へ移動。`tasks/result` → `tasks/get` ポーリング、`tasks/update` 追加、`tasks/list` 削除（SEP-2663）
  - **MRTRパターン**：`sampling/createMessage`、`elicitation/create`、`roots/list` 等のサーバー起点リクエストを廃し、サーバーは `resultType: "input_required"` と `inputRequests` を返し、クライアントは元リクエストを `inputResponses` 付きで再送（SEP-2322）
  - SSEストリーム再開（`Last-Event-ID`）削除。切断時はクライアントが新IDで再送必須
  - `tools/list` は**決定的な順序で返すべき**（クライアント側キャッシュ・LLMプロンプトキャッシュのヒット率向上のため）
  - `Mcp-Method` / `Mcp-Name` ヘッダ必須化、`x-mcp-header` によるツール引数からのカスタムヘッダ（SEP-2243）
  - list/read 系結果に `ttlMs` と `cacheScope` 必須（SEP-2549）
  - `inputSchema`/`outputSchema` は任意のJSON Schema 2020-12キーワードを許容、`structuredContent` は任意のJSON値（SEP-2106）
  - **非推奨**：Roots、Sampling、Logging（SEP-2577、移行先は「LLMプロバイダAPIを直接統合」等）、旧HTTP+SSEトランスポート、OAuth **Dynamic Client Registration（DCR）は非推奨化され Client ID Metadata Documents（CIMD）を推奨**（PR #2858）
  - 非推奨機能は最低12ヶ月の猶予期間（SEP-2596）
- 「draft」版changelogでも tasks 再設計（`tasks/get` ポーリング等）が記載されており、仕様は引き続き動いている — [MCP draft changelog](https://modelcontextprotocol.io/specification/draft/changelog.md)
- MCP公式トップは「Build MCP Apps（AIクライアント内で動くインタラクティブアプリ）」を拡張として案内 — [modelcontextprotocol.io](https://modelcontextprotocol.io/clients)

**クライアント別対応**
- **ChatGPT（Developer mode / フルMCPコネクタ）**：トランスポートは SSE と streaming HTTP。認証は OAuth / 認証なし / 混合（ツール単位でsecurity schemeを切替）。OAuthは静的クレデンシャル、CIMD、DCRに対応。read/write両方のツールが利用可能で、**カスタムサーバーに `search`/`fetch` ツールは必須ではない**。`readOnlyHint` アノテーションのないツールは書き込み扱いで**デフォルト確認ダイアログ**（会話単位で承認を記憶可、新規会話では再確認）。read系ツールは将来の更新を購読しない（リアルタイム更新は「MCP Events」が必要）。サーバー `instructions` は**先頭512文字で自己完結**させるべき — [OpenAI Developer mode](https://developers.openai.com/api/docs/guides/developer-mode)
- ChatGPTの対象プランは情報源で食い違い：開発者ドキュメント系はPro/Plus/Business/Enterprise/Edu（Web）、ヘルプセンターはBusiness/Enterprise/Edu中心。Business系では管理者のみが開発者モード有効化・アプリ展開可能 — [OpenAI Help Center](https://help.openai.com/en/articles/12584461-developer-mode-and-full-mcp-connectors-in-chatgpt)；[OpenAI Developer mode](https://developers.openai.com/api/docs/guides/developer-mode.md)（矛盾あり、要確認）
- **Claude Code**：MCPツール出力のデフォルト上限は **25,000トークン**、10,000トークン超で警告。`MAX_MCP_OUTPUT_TOKENS` 環境変数で変更可。超過時はツール結果ディレクトリにファイル保存しプレビューを注入する挙動 — [Claude Code issue #12241](https://github.com/anthropics/claude-code/issues/12241) / [fast.io解説](https://fast.io/resources/mcp-token-limit/)（二次情報）
- Claude Code の **Tool Search**：ツール定義を遅延ロードし、セッション開始時はツール名とサーバー instructions のみ読み込む。MCPツール記述がコンテキストの10%超を使う場合に発動 — [Claude Agent SDK tool search docs](https://code.claude.com/docs/en/agent-sdk/tool-search.md)
- 結果サイズの個別上書き `_meta["anthropic/maxResultSizeChars"]`（最大50万文字）の存在が issue で報告されているが公式ドキュメント未記載 — [claudeissues #42869](https://claudeissues.com/issue/42869-docs-mcp-docs-missing-meta-anthropic-maxresultsizechars-result-size-override)（未検証）
- **Cursor**：IDEでは**ツール合計40個のハードリミット**（先頭40個のみエージェントへ送信）がフォーラムで報告。スタッフは「ツールが多いとAIが正しく選べないため」と説明。CLIは全ツール定義を送るという報告もあり — [Cursor Forum: Tools limited to 40 total](https://forum.cursor.com/t/tools-limited-to-40-total/67976)；最新ビルドでは動的ロード対応との第三者主張あり（未検証）— [fast.io](https://fast.io/resources/mcp-tool-limit/)
- Claude.ai カスタムコネクタの構築ガイドは [claude.com/docs/connectors/building](https://claude.com/docs/connectors/building)、VS Code は [code.visualstudio.com MCP docs](https://code.visualstudio.com/docs/copilot/chat/mcp-servers)、Cursor は [cursor.com/docs/context/mcp](https://cursor.com/docs/context/mcp) に公式ドキュメントあり（本調査では詳細未取得）— [modelcontextprotocol.io](https://modelcontextprotocol.io/clients)

**SDK（Java/Spring中心）**
- Spring AI は `spring.ai.mcp.server.protocol=STATELESS` でステートレスStreamable-HTTPサーバーを構成可能（WebMVC/WebFlux starter）。**ステートレスサーバーはelicitation/sampling/pingなどクライアントへの要求を送れない** — [Spring AI Stateless MCP Servers](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-stateless-server-boot-starter-docs.html)
- Spring AI には 2026-07-28 仕様向けの `MODERN` プロトコル設定があり（ハンドシェイク・セッションなし、任意のインスタンスが任意のリクエストに応答可）、**MCP Java SDK 2.2.0 系以降**が必要 — [Spring AI MCP 2026-07-28 ("Modern") Servers](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-modern-server-boot-starter-docs.html)
- Spring AI 2.0 以降、Spring固有トランスポート（mcp-spring-webflux/webmvc）は MCP Java SDK から `org.springframework.ai` グループへ移管 — [Spring AI MCP overview 2.0](https://docs.spring.io/spring-ai/reference/2.0/api/mcp/mcp-overview.html)
- HTTP系サーバートランスポートは**デフォルトで無認証のJSON-RPCエンドポイント**を公開するため、認証層は自前で追加が必要 — [Spring AI MCP overview](https://docs.spring.io/spring-ai/reference/2.1/api/mcp/mcp-overview.html)

### Inferences
- **プリミティブ選択**：ChatGPT・Cursor・Claude・Gemini CLI等で最も確実に動くのは `tools`。`resources`/`prompts` はクライアント間で UI 露出が不均一で、モデルが自律的に読まない場合が多い（経験則、本調査で網羅的確認はできず）。よって「全機能をtoolsで提供し、resourcesは補助（例：`memory://profile` を添付可能にする）」が安全。
- **Sampling/elicitation 非依存**：Sampling は非推奨化されたため、要約・事実抽出などのLLM処理は**サーバー側で直接LLM API（またはローカルLLM）を呼ぶ**設計にすべき。これはクライアント非依存になり、コスト管理もサーバー側に集約できる。
- **ステートレス設計の利点**：2026-07-28仕様はセッションを廃したため、Cloudflare Workers やサーバーレス、複数インスタンス構成と相性が良い。ただし旧仕様（2025-06-18/2025-11-25）クライアントがまだ多い可能性が高く、**移行期は両方の仕様に応答できるSDK（Spring AI の STATELESS + MODERN、TS/Python SDKの最新版）**を選ぶべき。
- **ツール数は10個未満に抑える**：Cursor の40個制限、Claude Code の Tool Search 発動閾値、ChatGPT の確認ダイアログを考えると、少数の汎用ツール + `readOnlyHint` 正確付与が最適。`tools/list` の順序を固定するとプロンプトキャッシュに有利（仕様推奨）。
- **レスポンスサイズ**：Claude Code の 25k トークン上限を基準に、既定レスポンスは 2〜5k トークン、上限 ~10k（警告閾値）に収めるのが無難。
- **言語選択**：ユーザーのJava/OpenSearch資産を活かすなら Spring AI MCP（Modern/Stateless対応済み）が成熟度的に十分。TypeScript SDK は Cloudflare Workers との相性、Python SDK は ML/抽出パイプライン（mem0/Graphiti）との相性が利点。

### Gaps
- Gemini CLI、VS Code、Claude.ai カスタムコネクタの機能別対応マトリクス（resources/prompts/elicitation/MCP Apps/2026-07-28仕様対応状況）は一次情報を取得できず。公式クライアント一覧ページは現在概要のみで機能表が見当たらなかった。
- 各クライアントが 2026-07-28 仕様（ステートレス、`server/discover`）にどこまで対応済みかは不明。
- ChatGPT の応答サイズ上限・ツール数上限の公式数値は見つからず。
- MCP 公式 SDK のティア（TypeScript/Python/Java/Kotlin 等のサポートレベル）の公式情報は取得できず。

## Q2. リトリーバル設計（ハイブリッド検索、リランキング、チャンキング、埋め込み、GraphRAG、時系列KG）

### Takeaway
個人データ検索で一次ソースにより効果が定量化されているのは **Anthropic の Contextual Retrieval（文脈付きチャンク + BM25 + リランク）で検索失敗率 67% 減**。時系列知識グラフ（Zep/Graphiti）は「事実の更新・無効化」に強いが、ベンチマーク数値はベンダー自己申告が多く再現性に疑義がある。MVPはハイブリッド検索 + リランク + 文脈付与で始め、グラフは後段で追加するのが合理的。

### Cited Findings
- **Contextual Retrieval**（トップ20チャンク、ベースライン失敗率5.7%）：Contextual Embeddings で35%減（→3.7%）、+Contextual BM25 で49%減（→2.9%）、+リランクで**67%減（→1.9%）** — [Anthropic: Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)
- 各チャンクに通常 **50〜100トークン**の文脈を前置。プロンプトキャッシュ利用で文脈生成コストは**約1.02ドル/100万文書トークン（一回限り）**（800トークンチャンク、8kトークン文書の前提）— [同上](https://www.anthropic.com/news/contextual-retrieval)
- モデルに渡すのは**トップ20チャンク**が5や10より良好。リランク時は初段でトップ150を取得し上位20に絞る。埋め込みは Gemini Text 004 と Voyage が最も効果的と記載 — [同上](https://www.anthropic.com/news/contextual-retrieval)
- **Zep/Graphiti**：時系列を意識した知識グラフで、事実の有効期間を保持。**バイテンポラル**モデル（T：出来事の時系列、T′：取り込みのトランザクション順）— [Zep論文 arXiv:2501.13956](https://arxiv.org/abs/2501.13956v1)
- Graphiti は矛盾時に「履歴を保持したまま事実を自動無効化」— [getzep/graphiti GitHub](https://github.com/getzep/graphiti)
- Zep論文はベースライン比で最大18.5%の精度向上と応答レイテンシ90%削減を主張 — [arXiv:2501.13956](https://arxiv.org/html/2501.13956)
- **Qwen3-Embedding**（0.6B/4B/8B）：8BがMTEB多言語リーダーボード1位（2025-06-05時点、スコア70.58）。Qwen3 Reranker も同時公開 — [Qwen3 Embedding blog](https://qwenlm.github.io/blog/qwen3-embedding) / [arXiv:2506.05176](https://arxiv.org/html/2506.05176v3)（2025年6月時点のため要更新確認）
- 日本語埋め込み評価には JMTEB（sbintuitions/JMTEB）が旧 JapaneseEmbeddingEval より多様なタスクで評価 — [JapaneseEmbeddingEval](https://awesome.ecosyste.ms/projects/github.com%2Foshizo%2FJapaneseEmbeddingEval)

### Inferences
- **推奨パイプライン（MVP）**：①文書を構造（見出し/メールスレッド/チャットの会話単位）で 300〜800 トークンにチャンク化 → ②LLM（安価モデル、プロンプトキャッシュ）で文脈前置（Contextual Retrieval）→ ③BM25（日本語は Kuromoji/Sudachi 形態素解析。Fess/OpenSearch の資産がそのまま活きる）+ 密ベクトル → ④RRF等で融合 → ⑤クロスエンコーダリランク（初段150→20）。
- **日本語埋め込み候補**：Qwen3-Embedding（多言語、0.6Bならローカル実行可）、BGE-M3（dense+sparse+multi-vector を1モデルで出せるのでハイブリッドに便利）、ruri-v3（日本語特化）。JMTEB 上の直接比較は本調査で未取得なので、ユーザー自身のデータで小規模評価セット（50〜100クエリ）を作り比較するのが確実。
- **Late-interaction（ColBERT系）**：精度は高いがストレージがトークン数倍になるため、個人規模（数百万チャンク未満）でもMVPには過剰。リランカーで代替可能。
- **GraphRAG**：Microsoft型のコミュニティ要約GraphRAGは「全体を俯瞰する質問」には有効だが、取り込みLLMコストが高く、個人データの増分更新に不向き。個人メモリでは「エンティティ（人・プロジェクト・組織）+ 時系列事実」に絞った軽量グラフ（Graphiti型）の方が費用対効果が高いと推測。
- **時間軸**：個人データでは「最新はどれか」「いつ決めたか」が頻出クエリ。検索時に時刻減衰・期間フィルタ・`valid_from/valid_to` を扱えるスキーマを最初から設計すべき。

### Gaps
- JMTEB 上での Qwen3-Embedding / ruri-v3 / BGE-M3 / OpenAI text-embedding-3 / Gemini embedding の最新直接比較は取得できず。
- Late-interaction（ColBERT/ColPali）や GraphRAG を「個人メモリ」に適用した定量比較は見つからず。
- Contextual Retrieval の評価データセットは主にコード・論文等で、日本語・メール/チャット系での効果は未検証。

## Q3. メモリ管理（事実抽出、矛盾解決、忘却、出所、書き戻し、メモリツールAPI、ツール設計）とベンチマーク

### Takeaway
長期メモリのベンチマーク（LoCoMo、LongMemEval、BEAM）はベンダー自己申告値が乱立し、**同一条件の比較では大きく順位・数値が変わる**（例：Mem0 OSS版の独立評価 32.4% vs マネージド版自己申告 93.4%）。「どのOSSを入れれば解決」ではなく、**原文（エピソード）を常に保持しつつ、抽出事実を出所付き・時刻付きで上書き管理する二層構造**が実務上の正解に近い。ツールは少数・汎用・トークン効率重視で設計する。

### Cited Findings
**ベンチマークと各システムの結果**
- Mem0 自己申告：LoCoMo 92.5%、LongMemEval 94.4%、BEAM 1M 64.1% / 10M 48.6%、**クエリあたり約6.7K〜7.0Kトークン**、p50レイテンシ0.88〜1.09秒。旧版は LoCoMo 71.4、LongMemEval 67.8。LongMemEval内訳：single-session(user) 98.6、knowledge update 93.6、multi-session 88.0。フルコンテキストは25,000+トークン/クエリで、Mem0は3〜4倍低コストと主張 — [Mem0: AI Memory Benchmarks in 2026](https://mem0.ai/blog/ai-memory-benchmarks-in-2026)
- 同ページ自身が「各システムは同一モデル・同一ジャッジ・同一検索設定で実行されておらず直接比較不可」「ほとんどが自己申告」と注記。トークン/レイテンシを公表しているのは Mem0 のみ — [同上](https://mem0.ai/blog/ai-memory-benchmarks-in-2026)
- Zep：LoCoMo 自己申告 94.7% に対し、ByteRover の第三者テストでは 75.1%。LongMemEval は原論文で 71.2%（GPT-4o） — [同上](https://mem0.ai/blog/ai-memory-benchmarks-in-2026)；別途 gpt-5.4 リーダー/ジャッジで 90.2% の自己申告もあると報告 — [Atlan比較](https://atlan.com/know/best-ai-agent-memory-frameworks-2026/)（二次情報）
- Letta：LoCoMo 74.0（gpt-4o-mini、ファイルシステム型ストレージ、専用検索ツールなし）、LongMemEval の標準化された結果なし — [Atlan比較](https://atlan.com/know/best-ai-agent-memory-frameworks-2026/)（二次情報）
- 同一設定での比較（Leto論文）：LongMemEval で Mem0 約64%、Zep 約43%、Letta 約32% — [Leto: Utility-Centric Agent Memory, arXiv:2611.33005](https://arxiv.org/pdf/2611.33005)
- Mem0 OSS版の独立テストで LongMemEval 32.4%（マネージド版自己申告93.4%）という報告（単一ブログ、要注意）— [DEV Community](https://dev.to/everest_an/-i-benchmarked-ai-agent-memory-in-2026-and-the-numbers-tell-a-different-story-than-the-marketing-2ae4)
- ローカル Qwen 27B Q4 リーダーで LongMemEval-500 で95%、LoCoMo-1540 で90.91% の「source-aware accuracy」を主張する論文（MemStrata）— [arXiv:2610.05343](https://arxiv.org/pdf/2610.05343)（タイトルのみ確認、詳細未精査）
- 出所（provenance）を意識した長期メモリの研究も出ている — [Agent Zero Memory, arXiv:2608.29606](https://arxiv.org/pdf/2608.29606)（タイトルのみ確認）

**メモリツールAPI**
- Anthropic **memory tool**（`memory_20250818`、名前 `memory`）：Claude 4 以降で利用可能、**クライアントサイド実行**（Claudeが操作を要求し、アプリが自前ストレージで実行して tool_result を返す）。`/memories` パスプレフィックスをユーザー別ディレクトリやDBキーへマッピング。`view` 等のファイル操作的コマンド。`/memories` 外のパス拒否はハンドラ側の責務。Python SDKに `BetaLocalFilesystemMemoryTool` — [Claude Platform: Memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)

**ツール設計のベストプラクティス**
- Anthropic「Writing effective tools for agents」：サービス別・リソース別の**名前空間付与**（例：`asana_search`、`asana_projects_search`）でツール境界を明確化 — [Anthropic Engineering](https://www.anthropic.com/engineering/writing-tools-for-agents)
- 同記事の `response_format` enum（DETAILED/CONCISE）で出力量を制御する例（Slackスレッド例で DETAILED 206トークン vs CONCISE 72トークン）— 二次情報 [Qiita要約](https://qiita.com/nogataka/items/ee7a1c390ff0bff64f57) / [learn-anthropic mirror](https://learn-anthropic.pages.dev/en/articles/engineering/writing-tools-for-agents)（原文での数値は未確認）
- ChatGPT は `readOnlyHint` の有無で確認ダイアログを出し分ける（書き込み系の書き戻しツールは確認が出る前提で設計）— [OpenAI Developer mode](https://developers.openai.com/api/docs/guides/developer-mode)

### Inferences
- **二層メモリモデル（推奨）**：
  1. **エピソード層**（不変）：原文書・メール・会話ログ・AI会話履歴をそのまま保存（出所URI、取得時刻、ハッシュ）。
  2. **セマンティック層**（可変）：LLMで抽出した事実/嗜好/プロフィール。各事実に `source_ids[]`、`observed_at`、`valid_from/valid_to`、`confidence`、`superseded_by` を持たせる（Graphiti のバイテンポラル + 無効化モデルを簡略化）。
  - 矛盾解決は Mem0 型の「ADD/UPDATE/DELETE/NOOP 判定」をLLMで行い、DELETE は論理削除（無効化）に留めて監査可能にする。
  - 忘却は「削除」ではなく、ランキング時の時間減衰 + アクセス頻度ブースト + 明示的 `forget`（ハード削除はユーザー要求時のみ）で実装。
- **ベンチマーク解釈**：自己申告値の差（90%台 vs 30〜70%台）が大きいため、MVPでは LongMemEval-S の一部 + 自分の実データから作った評価セットで**自前の回帰テスト**を回すのが重要。リーダーモデルの性能が結果を大きく左右する点にも注意。
- **推奨ツールセット（7個前後、名前空間 `ctx_`）**：
  - `ctx_search(query, sources?, time_range?, limit=10, response_format=concise|detailed)` — ハイブリッド検索、スニペット + ID返却（readOnly）
  - `ctx_fetch(id, range?)` — 原文取得（ページング付き、readOnly）。ChatGPT系の search/fetch 慣習とも整合
  - `ctx_recall_profile(topic?)` — ユーザープロフィール/嗜好/進行中プロジェクトの要約（readOnly、1〜2kトークン）
  - `ctx_remember(content, kind=fact|preference|decision|note, source_client, related_ids?)` — 書き戻し（write、確認あり）
  - `ctx_forget(memory_id | query)` / `ctx_update_memory(memory_id, content)` — 修正（write、destructiveHint）
  - `ctx_timeline(entity|topic, time_range)` — 時系列ビュー（readOnly）
  - （任意）`ctx_ingest_conversation(transcript)` — AI会話の丸ごと投入→非同期で事実抽出
  - サーバー `instructions` 先頭512文字に「いつ search / remember を呼ぶべきか」を簡潔に記述（ChatGPT推奨に準拠）。
- **Anthropic memory tool との関係**：memory tool はクライアントサイド・ファイル型APIなので、APIで自作エージェントを作る場合は `/memories` ハンドラの裏側を本サーバーに接続する「アダプタ」として提供できる。Claude.ai/ChatGPT 等の既製クライアントからは MCP 経由で提供するのが現実的。

### Gaps
- OpenAI 側の「メモリ」API（ChatGPTメモリの外部エクスポート/APIアクセス、Responses API の会話状態等）の最新仕様は本調査で未確認。
- Letta / Basic Memory / mem0 OSS の最新アーキテクチャ詳細（2026年版）は未取得。
- 「書き戻し」による汚染（低品質な記憶の蓄積）を定量評価した研究は見つからず。

## Q4. ストレージ/ランタイム、コネクタ同期

### Takeaway
本調査では各ストレージの定量フットプリント比較の一次情報は取得できなかった。推論ベースでは、**単一バイナリ自己ホスト重視なら SQLite（FTS5 + sqlite-vec）または Postgres + pgvector**、**ユーザーの既存資産（Fess/OpenSearch、日本語形態素解析、クローラ）を最大活用するなら OpenSearch** が候補。個人規模ではストレージ選択より「取り込みパイプライン・増分同期・抽出品質」の方が成否を分ける。

### Cited Findings
- 本セクションの比較に関して、一次ソースによる定量データは本調査では取得できなかった（Gaps参照）。
- 参考：Spring AI のステートレス/Modern MCP サーバーは任意インスタンスが任意リクエストに応答可能で水平スケール向き — [Spring AI Modern Servers](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-modern-server-boot-starter-docs.html)

### Inferences
- **オプション比較（推論・一般知識ベース、数値は要検証）**：

| 選択肢 | 長所 | 短所 | 向く構成 |
|---|---|---|---|
| SQLite + FTS5 + sqlite-vec | 単一ファイル、バックアップ容易、RAM数百MB級、単一バイナリ配布可 | 日本語FTSはトークナイザ要工夫（trigram等）、並行書き込み弱い、ANNの成熟度 | 個人/NAS/ラップトップ、MVP |
| Postgres + pgvector (+ pg_bigm/PGroonga) | 成熟、トランザクション、グラフ的JOIN、マネージド多数 | 運用がやや重い、BM25品質は拡張依存 | VPS/クラウド、マルチユーザー化 |
| OpenSearch | BM25 + kNN + ハイブリッド検索パイプライン、Kuromoji/Sudachi、Fess資産・クローラ再利用 | JVMでRAM 1〜2GB以上、単一バイナリ化困難 | 既存Fessユーザー、データ量大 |
| LanceDB | 組込み・列指向・マルチモーダル、ファイルベース | FTS・日本語対応の成熟度要確認 | Python/Rust 埋め込み用途 |
| Tantivy | Rust製高速BM25、組込み | ベクトルは別途必要、日本語はlindera等 | Rust単一バイナリ |

- **ユーザー向け推奨**：2トラック
  - **A（最速MVP・単一バイナリ志向）**：TypeScript or Python MCPサーバー + SQLite(FTS5+sqlite-vec) + 外部埋め込みAPI/ローカル小型埋め込み。
  - **B（資産活用・スケール志向）**：Java/Spring AI MCP（Modern+Stateless）+ OpenSearch（ハイブリッド検索、Kuromoji/Sudachi）+ fess-crawler/Fess データストアプラグインでファイル・Web取り込み。ユーザーの専門性を最大活用でき差別化しやすい。
- **コネクタ同期**：Gmail（history ID による増分）、Google Drive（changes API の pageToken）、Slack（conversations.history の oldest/cursor）、Notion（last_edited_time）、GitHub（since/ETag）、ローカルファイル（inotify/FSEvents + ハッシュ）、ブラウザ履歴（拡張機能 or 履歴DBの定期読取）。共通の「カーソル保存 + 冪等アップサート + 削除トンボストーン」抽象を最初に作るべき。fess-crawler はWeb/ファイルに強く、SaaS系APIは別アダプタが必要。
- AI会話履歴（ChatGPT/Claude のエクスポートJSON）は定期手動インポート or ブラウザ拡張での取り込みが現実的。

### Gaps
- sqlite-vec / LanceDB / pgvector / OpenSearch の個人規模（〜100万チャンク）でのメモリ使用量・レイテンシ比較の一次データは未取得。
- 各SaaSのAPI制約（Gmail/Slackのレート制限、Slack APIの2025年以降の利用制限変更など）は未確認。

## Q5. デプロイ（ホームサーバー/NAS、VPS、Cloudflare、Tailscale）、マルチデバイス、バックアップ

### Takeaway
**リモートMCPとして Claude.ai / ChatGPT（クラウド側から接続）に使わせるには、公開HTTPSエンドポイントが必須**であり、Tailscale のような閉域だけでは Web 版クライアントから到達できない点が最大の設計制約。2026-07-28仕様のステートレス化により、Cloudflare Workers のようなサーバーレスフロントは適合しやすくなった。

### Cited Findings
- 2026-07-28 仕様ではセッションが廃止され、どのサーバーインスタンスでも任意のリクエストに応答可能 — [MCP changelog 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/changelog) / [Spring AI Modern Servers](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-modern-server-boot-starter-docs.html)
- ChatGPT は OAuth / 認証なし / 混合 をサポートし、OAuthは CIMD/DCR/静的クレデンシャル — [OpenAI Developer mode](https://developers.openai.com/api/docs/guides/developer-mode)
- MCP仕様ではDCRが非推奨化され CIMD が推奨 — [MCP changelog 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- MCP 公式サイト自体が Cloudflare AI Search ベースの検索API（`/.well-known/search`）を公開しており、エージェント向け検索エンドポイントの一例 — [modelcontextprotocol.io](https://modelcontextprotocol.io/specification/2026-07-28/changelog)

### Inferences
- **構成パターン**：
  1. **ホーム/NAS + トンネル**（Cloudflare Tunnel 等で公開HTTPS、データは自宅）：データ主権最大、コスト最小。停電・回線断が可用性リスク。
  2. **VPS（4〜8GB RAM）**：SQLite/Postgres構成なら月数〜十数ドル級、OpenSearch構成なら8GB以上推奨（推論）。
  3. **ハイブリッド**：Cloudflare Workers をMCPフロント（OAuth・レート制限・キャッシュ）にし、検索本体は自宅/VPS。ステートレス仕様と相性が良い。
  4. **Tailscale**：Claude Code / Cursor / Gemini CLI などローカルクライアントからの接続には有効だが、Claude.ai/ChatGPT のWeb版（クラウド側からの接続）には不可（Funnel等の公開機能が必要）。
- **バックアップ/エクスポート**：エピソード層は原文 + JSONL（メタデータ付き）、セマンティック層は JSONL/Markdown（Basic Memory 型の Markdown ファイル表現は可搬性・人間可読性が高い）。インデックス（ベクトル/BM25）は再生成可能な派生物として扱い、バックアップ対象から外すと容量・移行性が改善。

### Gaps
- Cloudflare Workers/Containers の MCP ホスティング最新機能・料金、Tailscale Funnel の制約は本調査で未確認。
- Claude.ai カスタムコネクタの接続元IP・要件（公開到達性、認証方式）の公式情報は未取得。

## Q6. コンテキストウィンドウ経済性（返却量、要約、トークンコスト、レイテンシ）

### Takeaway
実証値として、**Mem0 は約7Kトークン/クエリ・p50約1秒、フルコンテキストは25K+トークン**、Contextual Retrieval は**トップ20チャンク**が最適、Claude Code は**25Kトークン上限・10K超で警告**。これらから「既定 2〜5K、最大 ~10K トークン、p50 1秒未満（LLM処理なし検索パス）」を設計目標とするのが妥当。

### Cited Findings
- Mem0：約6.7K〜7.0Kトークン/クエリ、p50 0.88〜1.09秒、フルコンテキスト25,000+トークンの3〜4倍低コスト（自己申告）— [Mem0 blog](https://mem0.ai/blog/ai-memory-benchmarks-in-2026)
- Zep：同等クエリで約1.6Kトークン、レイテンシ90%削減（二次・論文主張）— [arXiv:2501.13956](https://arxiv.org/html/2501.13956)
- Contextual Retrieval：上位20チャンク（800トークンチャンク想定で最大16K）が5・10より良い — [Anthropic](https://www.anthropic.com/news/contextual-retrieval)
- Claude Code：MCP出力上限25,000トークン、10,000トークンで警告 — [fast.io](https://fast.io/resources/mcp-token-limit/)（二次情報）
- `response_format` による CONCISE/DETAILED 切替で約1/3に削減した例 — [Qiita要約](https://qiita.com/nogataka/items/ee7a1c390ff0bff64f57)（二次情報）
- `tools/list` を決定的順序にすることでLLMプロンプトキャッシュのヒット率を改善 — [MCP changelog 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/changelog)

### Inferences
- **2段階取得パターン**：`ctx_search` は短いスニペット（各100〜200トークン×10件 ≒ 2K）+ ID を返し、必要時のみ `ctx_fetch` で本文。これにより毎ターンのコストを抑え、Claude Code の上限・Cursor等の小さいコンテキストにも適合。
- **事前要約**：長文（メールスレッド・会議録）は取り込み時に要約を生成・保存し、検索結果では要約を返す。取り込み時LLMコストは Contextual Retrieval 相当で約1ドル/100万トークン程度（プロンプトキャッシュ前提、モデル価格に依存）。
- **プロフィール注入**：`ctx_recall_profile` は 1〜2K トークン固定長に圧縮し、会話冒頭で一回呼ぶ想定。
- **レイテンシ目標**：検索パス（LLM呼び出しなし）p50 < 300ms、リランク込み < 1s、書き戻し（事実抽出）は非同期キューで即時応答。

### Gaps
- 各クライアント（ChatGPT、Gemini CLI、Claude.ai）のツール応答トークン上限の公式値は不明。
- 個人データでの「返却トークン量 vs 回答品質」の曲線を示した研究は見つからず。

## Q7. MVPスコープと工数・コスト見積もり

### Takeaway
一次情報に基づく工数データは存在しないため以下は推論。**小チーム（1〜2名、ユーザー級の検索エンジニア）で 4〜6週間**あれば「3〜4ソースの取り込み + ハイブリッド検索 + 書き戻しメモリ + OAuth付きリモートMCP」のMVPは現実的。差別化要因は既存のエンタープライズ検索資産（日本語BM25、クローラ）と時系列・出所付きメモリ。

### Cited Findings
- 工数・コストに関する一次ソースは取得できず（Gaps参照）。設計前提として、ChatGPTは search/fetch 必須ではなく任意ツール可 — [OpenAI Developer mode](https://developers.openai.com/api/docs/guides/developer-mode)、Spring AIは2026-07-28仕様のサーバーを既にサポート — [Spring AI Modern Servers](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-modern-server-boot-starter-docs.html)、文脈付与コストは約1.02ドル/100万文書トークン — [Anthropic](https://www.anthropic.com/news/contextual-retrieval)

### Inferences
- **MVP機能（推論）**：
  1. リモートMCP（Streamable HTTP、ステートレス、OAuth：CIMD + DCRフォールバック）
  2. ツール5個：`ctx_search` / `ctx_fetch` / `ctx_remember` / `ctx_recall_profile` / `ctx_forget`（readOnlyHint/destructiveHint 正確付与）
  3. 取り込み：ローカルMarkdown/ファイル（Obsidian等）、Gmail、Google Calendar、AI会話エクスポート（ChatGPT/Claude JSON）
  4. ハイブリッド検索（BM25+ベクトル+RRF）、リランク、Contextual Retrieval
  5. 書き戻しメモリ（出所・時刻付き、LLMによる ADD/UPDATE/NOOP 判定）
  6. JSONL/Markdown エクスポート
- **段階的工数（1名フルタイム換算、推論）**：
  - 週1：MCPサーバー骨格・OAuth・接続検証（Claude Code / Claude.ai / ChatGPT / Cursor）
  - 週2：取り込みフレームワーク（カーソル・冪等アップサート）+ ローカルファイル + AI会話インポート
  - 週3：ハイブリッド検索 + 日本語トークナイズ + リランク + 文脈付与
  - 週4：書き戻しメモリ・プロフィール・矛盾解決
  - 週5〜6：Gmail/Calendar コネクタ、評価セット（LongMemEval-S一部 + 自作50〜100問）、運用（バックアップ、監視）
  - フェーズ2（+4〜8週）：時系列エンティティグラフ（Graphiti型）、Slack/Notion/GitHub/Drive、MCP Apps によるUI、マルチユーザー化
- **ランニングコスト（推論、個人1名・数十万文書規模）**：VPS 月10〜40ドル（OpenSearch構成なら上側）、取り込み時LLM（文脈付与・抽出）初期数ドル〜数十ドル + 月数ドル、埋め込みAPI 数ドル（ローカル埋め込みならGPU/CPU時間のみ）。
- **アーキテクチャ推奨**：ユーザーの強み（OpenSearch/Fess/Java）を考えると「Spring AI MCP（Modern/Stateless）+ OpenSearch ハイブリッド検索 + Python 抽出ワーカー（LLM事実抽出・埋め込み）」が差別化と速度の両立点。単一バイナリ配布を重視するなら SQLite 版を別ディストリビューションとして後から提供する。

### Gaps
- 同種プロダクト（Basic Memory、mem0 OpenMemory MCP、Letta、Supermemory 等）の開発規模・工数の公開データは見つからず。
- LLM/埋め込みAPIの2026年12月時点の正確な単価は未確認（コスト見積もりは要再計算）。
