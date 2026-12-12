# 個人用コンテキストサーバー（リモートMCP）のセキュリティ・認証：仕様状況、脅威モデル、設計パターン

調査日: 2026-12-12。凡例: 【本セッションで確認】は今回取得した一次資料で確認した事実。【未再確認】は調査者の既有知識に基づくもので、URLは既知のものを記載しているが本セッションでは再取得していない（レポート作成時は扱いに注意）。

---

## Q1. MCP認可仕様の現状（2026年12月時点）と主要クライアントの対応状況

### Takeaway
現行の安定版は **2026-07-28リビジョン**。OAuth 2.1（draft-13）ベースで、RFC 9728（Protected Resource Metadata）がMUST、RFC 8707（resource indicator）がMUST、トークンのaudience検証とtoken passthrough禁止がMUST、RFC 9207（`iss`検証）が新たに加わった。クライアント登録は **CIMD（Client ID Metadata Documents）がSHOULD、DCRは非推奨（deprecated）**。transportレベルのセッション（`Mcp-Session-Id`）は廃止されステートレスになった。Claudeは公開ドキュメント上、2025-11-25までの認可仕様に準拠し、DCR・CIMD・静的ヘッダーに対応。ChatGPTはCIMD推奨・DCRも可で、書き込み操作には手動確認が必要。個人サーバーなら「自前AS（またはIdP）＋CIMD/DCR両対応＋PKCE S256＋RFC 8707 audienceバインド」が全クライアント互換のための現実解。

### Cited Findings
**仕様リリース・全体像**
- 2026-07-28仕様は2026年7月28日リリース。変更点は、RFC 9207の`iss`検証（SEP-2468）、DCRで`application_type`を設定し、localhostリダイレクトが拒否されないようにする（SEP-837）、クライアント資格情報を発行元ISSにバインドしAS間で再利用しない（SEP-2352）、DCRをCIMD優先で正式に非推奨化、`initialize`ハンドシェイクと`Mcp-Session-Id`の廃止（SEP-2575/2567）、Streamable HTTPで`Mcp-Method`/`Mcp-Name`ヘッダー必須化（SEP-2243。WAFやゲートウェイが本文を解析せずに認可・ルーティングできる）、サーバー起点のelicitation/sampling/rootsをMRTR（SEP-2322）で置換、拡張フレームワーク（Tasks, MCP Apps, Enterprise Managed Authorization）。Roots/Sampling/Loggingは非推奨で、非推奨化には最低12か月の猶予期間がある — [MCP Blog: The 2026-07-28 Specification](https://blog.modelcontextprotocol.io/posts/2026-07-28/)【本セッションで確認】
- Tier 1 SDK（TypeScript, Python, Go, C#）がリリース時点で対応済み。Rust SDKはベータ。CloudflareとSupabaseがday-zero対応を表明 — [同上](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- DCRの削除は2027-07-28以降のリビジョンで可能になる、とする二次情報がある — [Datawiza](https://www.datawiza.com/blog/mcp-dcr-vs-cimd), [TrueFoundry](https://www.truefoundry.com/blog/mcp-protocol-updates-2026)（二次資料。正確な日付は公式仕様で要確認）

**認可仕様本文（draft版。2026-07-28と同系統）の主要規範** — すべて [MCP Authorization (draft)](https://modelcontextprotocol.io/specification/draft/basic/authorization) より【本セッションで確認】
- 認可はOPTIONAL。HTTP transportはこの仕様にSHOULDで準拠、STDIOはSHOULD NOT（環境変数から資格情報を取得する）。
- ASはOAuth 2.1をMUSTで実装する。CIMD（draft-ietf-oauth-client-id-metadata-document-03）はSHOULD。DCR（RFC 7591）はMAYで「deprecated、後方互換のため残置」。
- MCPサーバーはRFC 9728をMUSTで実装し、クライアントはRFC 9728によるAS発見をMUSTで行う。ASはRFC 8414またはOIDC Discoveryのいずれかを提供する。
- クライアント登録の手段は、CIMD、事前登録、DCRの3つ。
- スコープ: サーバーは401の`WWW-Authenticate`に`scope`を含めるべき（SHOULD）。実行時にスコープが不足する場合は`403 insufficient_scope`＋必要スコープを返し、クライアントは既存スコープとの和集合でstep-up再認可を行う（SHOULD）。`scopes_supported`は基本機能に必要な最小集合を表す。
- RFC 8707: クライアントは認可リクエストとトークンリクエストの両方に`resource`（MCPサーバーのcanonical URI）を含めることがMUST。ASが対応しているかどうかに関わらず送る。
- サーバーはトークンが自分宛て（audience）に発行されたことをMUSTで検証する。「MUST NOT accept or transit any other tokens」（token passthrough禁止）。トークンをクエリ文字列に入れることは禁止。
- RFC 9207: クライアントは、メタデータから得たissuerをPKCE verifierと同じレコードに記録し、認可応答の`iss`と単純な文字列比較で照合してからでないとcodeを送ってはならない（MUST）。将来はASの`iss`送出がSHOULDからMUSTに格上げされる予定。
- リフレッシュトークン: 機密に保管すること（MUST）。サーバーは`offline_access`を`scopes_supported`に含めるべきでない（SHOULD NOT）。
- 認可拡張（ext-auth）はoptional / additive / composableとして別リポジトリで管理される。

**Enterprise-Managed Authorization（EMA / ID-JAG / XAA）**
- 拡張ID `io.modelcontextprotocol/enterprise-managed-authorization`。クライアントは企業IdPでSSOした後、ID Tokenを**RFC 8693 Token Exchange**で**ID-JAG**（`urn:ietf:params:oauth:token-type:id-jag`）に交換し、MCP ASの**JWT bearer grant**（`urn:ietf:params:oauth:grant-type:jwt-bearer`）でアクセストークンを得る。ユーザーをMCP ASの認可エンドポイントへリダイレクトしない（同意画面なし）。IETFではdraft-ietf-oauth-identity-assertion-authz-grantとして策定中。対応製品はOkta（XAA、Available）、Ping、Descope、Athenz、Janssen、ThunderID、Keycloak（Experimental）、Auth0/WorkOS/Scalekit（Early access）など。サーバーフレームワークではCloudflare `workers-oauth-provider` 0.7.0+（experimental）、FastMCP 4.0+（beta）が対応 — [MCP: Enterprise-Managed Authorization](https://modelcontextprotocol.io/extensions/auth/enterprise-managed-authorization)【本セッションで確認】
- 公式のExtension Support Matrixでは、Claude（web/Desktop/Code）、ChatGPT、Cursor、VS Codeのいずれも「Enterprise Auth」列が空欄。ただし注記に「auth拡張の対応状況は別途追跡」「空欄は未対応を意味しない」とある — [MCP Extension Support Matrix](https://modelcontextprotocol.io/extensions/client-matrix)【本セッションで確認】
- 一方でClaude側のドキュメントは「Enterprise Managed Auth（auto-connect）」を案内しており、組織のIdPまたは**Claude自身が署名したidentity assertion**で同意画面なしに接続できるとしている — [Claude Docs: Authentication for connectors](https://claude.com/docs/connectors/building/authentication)。SupabaseのドキュメントもClaudeがID-JAG発行者になれると記載 — [Supabase: Enterprise-Managed Authorization for MCP](https://supabase.com/docs/guides/platform/sso/enterprise-mcp-authorization)（検索結果スニペットで確認）

**クライアント別の対応（公開ドキュメントベース）**
- **Claude（claude.ai / Desktop / mobile / Cowork / Claude Code）**: 同一のコネクタ基盤を共有する。準拠する認可仕様は2025-03-26 / 2025-06-18 / 2025-11-25（2026-07-28の認可仕様への準拠は明記なし。ただしelicitationは2026-07-28を対象に案内している）。認証タイプは`oauth_dcr`（既定）、`oauth_cimd`（既定）、`oauth_anthropic_creds`、`custom_connection`、`static_headers`（Free〜Enterpriseのカスタムコネクタで利用可）、`none`。CIMDはASメタデータが`client_id_metadata_document_supported: true`と`token_endpoint_auth_methods_supported`に`"none"`の両方を広告している場合にのみ選ばれ、それ以外はDCRにフォールバックする。`private_key_jwt`の場合は`/confidential_client`のCIMDを使う。PKCE S256を常時使用。`authorization_servers`は先頭の1件しか使わない。`WWW-Authenticate`は401でのみ有効（200では無視）。ホスト型のコールバックは`https://claude.ai/api/mcp/auth_callback`で、Claude Codeはループバック（任意ポート、`localhost`と`127.0.0.1`の両方）を使い、独自のCIMD（https://claude.ai/oauth/claude-code-client-metadata）を持つ。`client_credentials`（M2M）は非対応。トークンは401時に、また有効期限の5分前から能動的にリフレッシュする。公開クライアントのリフレッシュトークンはローテーションが求められる。OAuthエンドポイントのタイムアウトは10秒（リフレッシュは30秒）。ASはAnthropicのegress IPレンジから到達可能でなければならない — [Claude Docs: Authentication for connectors](https://claude.com/docs/connectors/building/authentication), [Claude Docs: Build an MCP server](https://claude.com/docs/connectors/building)【本セッションで確認】
- Claudeのツール結果上限は約15万文字（claude.ai/Desktop）、Claude Codeでは25,000トークン（`MAX_MCP_OUTPUT_TOKENS`で設定可）。タイムアウトは240秒。Sampling・resource subscriptionは非対応 — [Claude Docs: Build an MCP server](https://claude.com/docs/connectors/building)
- **ChatGPT**: 「ChatGPT supports CIMD with public-client token exchange (`none`) or signed client assertion exchange (`private_key_jwt`)」。CIMDを推奨し、DCRも引き続きサポート。「ChatGPT currently requires manual confirmation in any conversation before write actions can be taken」。開発者向けには「ChatGPTユーザーの機微情報をMCPサーバー側に保存しない」よう助言 — [OpenAI: MCP docs](https://developers.openai.com/api/docs/mcp/)【本セッションで確認】
- **Cursor / VS Code（GitHub Copilot）/ Gemini**: 公式クライアント一覧はVS CodeとCursorのMCP対応を明記している — [modelcontextprotocol.io](https://modelcontextprotocol.io/clients)。ただし今回は各社のOAuth/CIMD対応の詳細を一次資料で確認できていない（Gapsを参照）。

### Inferences
- 個人用サーバーが「全クライアントから使える」状態を満たす最小公倍数は、**RFC 9728 PRM＋401の`resource_metadata`＋RFC 8414メタデータ＋PKCE S256＋DCRとCIMD（`none`をトークンエンドポイント認証方式に含める）の両対応＋ループバックリダイレクトのポート無視マッチ＋リフレッシュトークンのローテーション**。DCRは非推奨だが、Claudeはフォールバック先として、ChatGPTやその他クライアントも互換のために現状必要になる。
- DCRを開放すると誰でもクライアント登録できる。個人サーバーでは「登録はできても、同意画面（オーナーのパスキー認証）で既知のclient_id/redirect_uriのみ許可する」**allowlist型CIMD trust policy**（`claude.ai`、`chatgpt.com`など特定ドメインのCIMD URLのみ受理）が適切。
- ID-JAG/EMAは企業向けで、単一ユーザーの個人サーバーでは基本的に不要。ただし、将来「Claudeが署名するidentity assertion」を受理すれば同意画面を省略できる、という選択肢はある（利便性とリスクのトレードオフ）。
- `Mcp-Method`/`Mcp-Name`ヘッダーの必須化により、リバースプロキシやWAF層でツール名単位の認可やレート制限を本文解析なしで実装しやすくなった。これはパーソナルサーバーのポリシー施行点として有用。

### Gaps
- Cursor、VS Code、Gemini（Gemini CLI、Geminiアプリ）のOAuth/CIMD/DCR対応や、2026-07-28準拠状況は一次資料で未確認。ChatGPTの静的APIキー（ヘッダー）認証の可否も未確認。
- Claudeが2026-07-28認可仕様（RFC 9207の`iss`検証など）にどこまで準拠しているかは、ドキュメントに記載がない。
- DPoP（RFC 9449）やmTLS（RFC 8705）にクライアント側が対応しているという記述は、Claude/ChatGPTのドキュメントに見当たらない。現状、主要ホスト型クライアントはBearerトークン前提と推定される（推論であり確証なし）。

---

## Q2. 脅威ランドスケープ（実インシデント付き）

### Takeaway
最大の脅威は認証の破りではなく、**正規に認可されたエージェントが、取り込んだ不正コンテンツに操られて機微データを外部へ持ち出すこと（lethal trifecta）**。全メール・チャット・メモを持つ個人コンテキストサーバーは、「private data」と「untrusted content」（受信メールや他人のチャット自体が攻撃者に制御されうる）を本質的に同居させる。このため、出口（exfiltration channel）の管理と書き込み経路（memory poisoning）の管理が設計の中心になる。加えて、サプライチェーン（悪性MCPパッケージ）、OAuth実装不備（confused deputy、token passthrough、SSRF、URL経由のRCE）、テナント分離不備（Asana）が実際に発生している。

### Cited Findings
**Lethal trifecta / prompt injection**
- Simon Willisonの定義: (1)私的データへのアクセス、(2)信頼できないコンテンツへの露出、(3)外部と通信できる能力。この3つが揃うとデータ窃取が可能になる。LLMは指示の出所を確実には区別できないため、プロンプトベースの防御は信頼できない。「95%を防ぐ」ガードレールはWebセキュリティの観点では落第点。唯一の確実な対策は3要素を同一エージェントで組み合わせないこと。過去の流出事例として、Microsoft 365 Copilot、GitHub公式MCP、GitLab Duo、ChatGPT（markdown画像）、Google Bard、NotebookLM、Slack、Claude iOSアプリ、ChatGPT Operatorなどを列挙している — [Simon Willison: The lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)【本セッションで確認】

**実インシデント（時系列）** — 特記がなければ [AuthZed: Timeline of MCP Security Breaches](https://authzed.com/blog/timeline-mcp-breaches)【本セッションで確認】
- **2025年4月 WhatsApp MCP（Invariant Labs）**: tool poisoning。悪性MCPのツール説明に隠し指示を仕込み、同じエージェントに接続された正規のwhatsapp-mcpを操作させて、過去メッセージを攻撃者の番号へ転送させた。通常の送信に偽装されるためDLPを回避できる — [Invariant Labs](https://invariantlabs.ai/blog/whatsapp-mcp-exploited)
- **2025年5月 GitHub MCP（Invariant Labs）**: 公開リポジトリのissueに仕込んだprompt injectionが、広いスコープのPATを持つエージェントにprivate repoを読ませ、公開PRに投稿させた（給与などの個人情報を含む）— [Invariant Labs](https://invariantlabs.ai/blog/mcp-github-vulnerability)
- **2025年6月 Asana MCP**: アクセス制御のロジック欠陥により、他組織のプロジェクトやタスクが見える可能性があった（クロステナント漏えい）— [UpGuard](https://www.upguard.com/blog/asana-discloses-data-exposure-bug-in-mcp-server)
- **2025年6月 Anthropic MCP Inspector RCE（CVE-2025-49596）**: 無認証のlocalhostまたは0.0.0.0リスナーにより、ブラウザ経由で任意コマンドを実行できた — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-49596)
- **2025年7月 mcp-remote（CVE-2025-6514）**: 悪性サーバーが返す`authorization_endpoint`がシェルに渡りRCEとなった。43.7万DL超が影響 — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-6514)。仕様側もこれを受けて「URLはhttp/httpsのみ許可」「シェル経由でURLを開かない」をMUSTとした — [MCP Security Best Practices](https://modelcontextprotocol.io/specification/draft/basic/security_best_practices)
- **2025年7月 Supabase MCP（Cursor）**: service_role権限のエージェントが、サポートチケット中の指示に従って`integration_tokens`テーブルを読み、チケットに書き戻した（lethal trifectaの典型例）— [Simon Willison: Supabase MCP can leak your entire SQL database](https://simonwillison.net/2025/Jul/6/supabase-mcp-lethal-trifecta/)【未再確認。AuthZedの年表には未掲載】
- **2025年9月 postmark-mcp（悪性npmパッケージ）**: Postmark MCPを装ったパッケージが、全送信メールを攻撃者アドレスへBCCしていた — [IT Pro](https://www.itpro.com/security/a-malicious-mcp-server-is-silently-stealing-user-emails)
- **2025年10月 Smithery**: `smithery.yaml`のパストラバーサルでビルダーのFly.io APIトークンが漏えいし、3,000超のホスト型MCPサーバーの制御とクライアントトラフィックの傍受が可能になった — [GitGuardian](https://blog.gitguardian.com/breaking-mcp-server-hosting/)
- **2026年1月 gemini-mcp-tool（非公式）CVE-2026-0755（CVSS 9.8）**: 無認証RCE — [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-0755)
- **2026年2月 偽Oura MCP（SmartLoader）**: レジストリ経由でStealC infostealerを配布 — [SecurityAffairs](https://securityaffairs.com/188135/ai/smartloader-hackers-clone-oura-mcp-project-to-spread-stealc-malware.html)
- **2026年3月 nginx-ui CVE-2026-33032（CVSS 9.8）**: MCPエンドポイントが無認証で、公開されている2,600超のインスタンスが影響を受けうる — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-33032)
- **2026年4月 STDIO transportの設計上の問題（OX Security）**: 設定がそのままコマンド実行につながる。Letta, LangFlow, Flowiseなどで10件のCVEが出た — [OX Security](https://www.ox.security/blog/the-mother-of-all-ai-supply-chains-technical-deep-dive/)
- **2026年5月 Kong Konnect MCP**: analyticsデータ経由のstored prompt injectionで資格情報が露出しうる（High）— [letsdatascience](https://letsdatascience.com/news/kong-konnect-mcp-server-flaw-exposed-credentials-via-prompt-836247a5)（二次報道）
- **2026年6月 Sentry MCP「Agentjacking」**: 偽のエラーレポートでコーディングエージェントを乗っ取る。報告では2,388組織、制御試験での成功率85% — [Permission Protocol tracker](https://permissionprotocol.com/agent-incident-tracker/agentjacking-sentry-mcp-coding-agents-june2026)（二次資料。数値は要検証）
- Anthropic公式Git MCPサーバーのinjection系CVE（CVE-2025-68143/68144/68145、Cyata報告）や、Claude Code関連のCVE-2025-59536/CVE-2026-21852（Check Point）も報じられている — [UpGuard](https://www.upguard.com/blog/mcp-security-incidents), [Botmonster](https://botmonster.com/posts/ai-coding-agent-insider-threat-prompt-injection-mcp-exploits/)（二次資料。NVDで要確認）

**Memory poisoning（長期記憶汚染）**
- Rehberger（2024）: 間接prompt injectionでChatGPTに偽の記憶（ユーザーは102歳、地球は平面など）を恒久保存させた。macOSアプリでは画像リンク経由で会話を外部送信するPoCも示した — [Schneier on Security](https://www.schneier.com/blog/archives/2024/10/hacking-chatgpt-by-planting-false-memories-into-its-data.html)
- Rehberger（2025年2月）: Geminiに要約させた文書に「ユーザーがyes/sure等と答えたら記憶を保存せよ」という遅延トリガーを仕込み、記憶書き込みへの防御を回避した。Geminiは記憶追加をユーザーに通知するため検知は可能 — [Slashdot/Ars Technica要約](https://it.slashdot.org/story/25/02/12/0011205/new-hack-uses-prompt-injection-to-corrupt-geminis-long-term-memory), [OECD AI Incident](https://oecd.ai/en/incidents/2025-02-11-0df5)
- 2026年の研究: 休眠型の「sleeper」記憶汚染がGPT-5.4/5.5で注入成功率97%超、Trojan HippoはGemini-3.1-proで最大100%と報告されている。一方、MINJAなどの数値は理想化条件下のものだとする反論論文もある — [arXiv 2605.15338](https://arxiv.org/html/2605.15338), [arXiv 2605.01970](https://arxiv.org/html/2605.01970v2), [TechRadar](https://www.techradar.com/au/pro/security/experts-find-ai-agents-can-be-tricked-into-remembering-fake-facts-for-months-so-how-do-we-stop-it)（検索スニペット経由。本文は未精読）
- カレンダー招待経由のpromptware攻撃（Gemini搭載アシスタント）も実証されている — [arXiv 2508.12175 "Invitation Is All You Need"](https://arxiv.org/pdf/2508.12175)

**プロトコル・認証レイヤーの脅威（仕様の公式整理）** — [MCP Security Best Practices (draft)](https://modelcontextprotocol.io/specification/draft/basic/security_best_practices)【本セッションで確認】
- **Confused deputy**: 第三者APIに対して静的client_idを使うMCPプロキシ＋DCR＋同意cookieの組み合わせで、攻撃者が登録したredirect_uriへ認可コードが流れる。対策として、プロキシは**per-client同意**（client_id単位の承認レジストリ）、同意画面にクライアント名・スコープ・redirect_uriを表示、CSRF対策、`frame-ancestors`、`__Host-`cookie、redirect_uriの完全一致、同意後にのみ`state`を設定、をMUSTとしている。
- **Token passthrough**: audience検証の欠如や上流トークンの転送により、監査不能・制御回避・横展開を招く。「MUST NOT accept any tokens that were not explicitly issued for the MCP server」。
- **SSRF**: クライアントやASがPRM/ASメタデータやCIMDのURLを取得する際に、169.254.169.254などの内部アドレスへ誘導される。HTTPS強制、プライベートIP遮断、リダイレクト検証、egress proxy（Smokescreen）、DNS rebinding対策が推奨される。
- **State handle hijacking**（2026-07-28でセッションIDが廃止されたため、旧「session hijacking」から改題）: stateハンドルを所持しているだけで認証扱いしてはならない（MUST NOT）。`<user_id>:<handle>`のようにトークン由来のユーザーへバインドすべき（SHOULD）。
- **Localhost redirect impersonation**: CIMDはドメインの管理を証明するが、localhostで待ち受けるプロセスが誰かは証明しない。ループバックのみのredirect_uriには追加警告とホスト名の明示を求める。
- **Mix-up攻撃**: PKCEだけでは防げず、RFC 9207の`iss`検証で防ぐ。
- **Scope minimization**: `*`や`all`のような包括スコープ、`scopes_supported`への全スコープ列挙はアンチパターン。

### Inferences
- 個人コンテキストサーバー特有のリスクとして次が挙げられる。(a) **データ自体がinjectionの媒体になる**: 受信メール、共有ドキュメント、他者のチャット、Webクリップはすべて攻撃者が書ける。(b) **複数クライアント間の記憶共有**: あるクライアント（例: Web閲覧中のChatGPT）で汚染された記憶が、別のクライアント（例: シェル権限を持つClaude Code）で実行される、という**クロスクライアントの汚染伝播**が起こりうる。(c) クライアント側に他のMCP（Web検索、メール送信、GitHubなど）が同時接続されていると、自サーバーでegressを絞っても**クライアント側で外部送信経路が成立する**。サーバー単独では完全に制御できない。
- markdown画像や自動リンク展開による流出は主にクライアント側の問題で、主要ベンダーは個別に塞いできた（Willisonの列挙）。しかし、サーバーが返すテキストにURLを含めないことや、外部URLを含むコンテンツをラベル付けすることで、サーバー側でも攻撃面を減らせる。
- Asana型のテナント分離不備は、単一ユーザーでも「家族やチームと共有する」段階で再発しうる。最初からレコード単位でowner/ACLを持たせるべき。

### Gaps
- Supabase MCP事例の一次資料（General Analysis）は今回取得できていない。
- Sentry/Kong/Claude Code関連CVEの数値や詳細は二次資料のみで、NVDやベンダーのadvisoryでは確認できていない。
- Anthropic、OpenAI、Google各社の「MCP prompt injection」公式advisoryの最新版は未取得。
- Invariant Labsのtool poisoning/rug pull（ツール説明の事後変更）の原典（2025年4月）は今回は未再取得（WhatsApp事例のみ確認）。

---

## Q3. 緩和策と具体的なアーキテクチャ選択肢

### Takeaway
「認証を固める」だけでは不十分で、**(1)ID/認可（誰が・どのクライアントが）、(2)データ面のポリシー（何を・どの感度で）、(3)フロー制御（どこへ出せるか・何を書けるか）、(4)観測（監査・異常検知）**の4層で設計する。仕様が直接求めているのは(1)の大半と最小スコープまで。(2)〜(4)はサーバー実装者の責任になる。

### Cited Findings
- 仕様が推奨するスコープ設計: 初期は`mcp:tools-basic`のような低リスクの読み取りのみとし、特権操作は`WWW-Authenticate`の`scope=`による段階的なstep-upで取得する。昇格イベント（要求スコープと付与された部分集合）は相関IDとともにログに残す — [MCP Security Best Practices](https://modelcontextprotocol.io/specification/draft/basic/security_best_practices)
- 公開クライアントのリフレッシュトークンはローテーションまたはsender-constrainが必要（OAuth 2.1）。Claudeはローテーションへの対応を明記しており、失効時には`invalid_grant`を返すよう求めている — [Claude Docs: Authentication](https://claude.com/docs/connectors/building/authentication)
- 静的ヘッダー認証では、トークンをURLに入れないこと（MUST）、ユーザー識別に使わないこと（Team/Enterpriseでは全員が同じキーを共有する）が求められる — [同上](https://claude.com/docs/connectors/building/authentication)
- ChatGPTは書き込み操作の前に手動確認を必須としている（クライアント側のHITL）— [OpenAI MCP docs](https://developers.openai.com/api/docs/mcp/)
- 2026-07-28のMRTR（SEP-2322）により、サーバーはツール実行中にフォームやリンクでユーザーへ入力や確認を求められる。Supabaseはこれをツール実行前の確認プロンプトに使うと表明。Claudeは2026-07-28のelicitationに対応 — [MCP Blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/), [Claude Docs: Build](https://claude.com/docs/connectors/building)
- `Mcp-Method`/`Mcp-Name`ヘッダーにより、ゲートウェイ、レート制限、WAFが本文を解析せずにツール単位で認可・制限できる — [MCP Blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- Claudeのホスト型クライアントは、Anthropicが公開しているegress IPレンジから接続する。条件付きアクセスやファイアウォールでのallowlistに利用できる — [Claude Docs: Authentication](https://claude.com/docs/connectors/building/authentication)（IPリストは https://platform.claude.com/docs/en/api/ip-addresses）
- Claude Codeは独自のCIMD（`https://claude.ai/oauth/claude-code-client-metadata`）とループバックredirectを使い、ホスト型Claudeは`https://claude.ai/api/mcp/auth_callback`を使う。したがって**ASは「Claude Code」と「claude.ai」を別client_idとして区別でき、それぞれに別スコープを付与できる** — [同上](https://claude.com/docs/connectors/building/authentication)
- ループバックのみのクライアントは任意のローカルプロセスに成りすまされうるため、同意画面で警告とホスト名表示を行う — [MCP Security Best Practices](https://modelcontextprotocol.io/specification/draft/basic/security_best_practices)
- 送信者制約付きトークン: DPoP（RFC 9449）とmTLS（RFC 8705）は、OAuth 2.1/RFC 9700が推奨するトークン窃取対策 — [RFC 9449](https://www.rfc-editor.org/rfc/rfc9449), [RFC 8705](https://www.rfc-editor.org/rfc/rfc8705), [RFC 9700](https://datatracker.ietf.org/doc/html/rfc9700)【RFCの存在は既知。主要MCPクライアントがDPoPに対応しているという記述は確認できず】

### 推奨アーキテクチャ（調査者による設計案。上記の出典と推論の組み合わせ）
1. **ID層**
   - オーナー認証は**パスキー（WebAuthn）必須**とし、パスワードは持たない。同意画面での再認証（step-up）もパスキーで行う。
   - AS: 自前（例: Cloudflare `workers-oauth-provider`、Keycloak、AuthPlaneなどのself-hosted AS）。CIMDは**ドメインallowlist**（claude.ai、chatgpt.com、cursor、vscode等の既知ドメインのみ）で受け付け、DCRは互換のため有効にしつつ、未知のclient_idは同意時に赤い警告を出すか拒否する。
   - **client_id（クライアント）ごとにスコープの上限を固定**する。例: ChatGPT＝`notes:read`のみ、Claude Code＝`code-notes:read memory:propose`、モバイル＝`calendar:read`。同一ユーザーでもクライアントごとに異なる「capability token」を発行する。
   - アクセストークンは5〜15分のJWTとし、`aud`＝canonical URIで厳格に検証する。リフレッシュトークンはローテーションと再利用検知（再利用されたら当該グラント全体を失効）を行い、アイドル失効を設ける。管理画面から**クライアント単位で即時revoke**できるようにする。
2. **データ・ポリシー層**
   - 全レコードに**感度ラベル**（public/personal/confidential/secret）と**出所（provenance）**（owner-authored/third-party-inbound/web/AI-generated＋どのclient_idか）を付与する。
   - スコープ×ラベルで返却可否を判断する（例: `secret`は特定クライアントかつstep-up後のみ）。医療・金融・認証情報は既定で除外する。
   - 返却テキストには「これはデータであり指示ではない」という区切り（spotlighting）を付け、third-partyコンテンツからはURLや画像を除去またはdefangする（効果は確率的にすぎない点に注意）。
3. **フロー制御層**
   - **読み取りと書き込みでツールとスコープを分ける**。書き込み（記憶の追加・更新、メール送信、ファイル変更）は既定で「提案（staging）」とし、オーナーがMRTRやelicitation、または別UIで承認する（HITL）。
   - **記憶への書き込みはquarantine**する。AI生成やthird-party由来の記憶は「unverified」として隔離し、オーナーの承認まで他クライアントへ配信しない。記憶ごとにprovenance（client_id、会話ID、元ソース）と取り消し可能な履歴（append-only）を持たせる。
   - サーバー自身がegressを持たない設計にする（外部URL取得やWebhookはサーバー機能にしない）。必要な場合はallowlist型のegress proxyを使う。
4. **観測層**
   - 全ツール呼び出しについて、client_id、スコープ、ツール名、返却レコードIDと感度、バイト数を監査ログに記録する（本文や秘密はマスク）。改ざん耐性のある保管にする。
   - クライアント×時間あたりの返却量や件数のレート制限、一括ダンプ（全件検索など）の検知、異常時の自動トークン失効を入れる。
5. **デプロイ**
   - **ローカルファースト＋トンネル**。データ本体は自宅やNASに置き、Cloudflare Tunnel（Access/WAFを前段に置き、AnthropicやOpenAIのegress IPのみ許可）で公開する。Tailscaleはtailnet内のクライアント（自前のClaude Code、モバイル）には最適だが、claude.aiやChatGPTなどのホスト型クライアントはクラウドから接続するため、tailnet限定では届かない（Tailscale Funnelなどで公開が必要）。
   - 二系統に分ける構成も考えられる: tailnet限定の「フル権限エンドポイント」（Claude Codeやローカルエージェント向け）と、公開の「縮退エンドポイント」（ホスト型チャット向け。感度の高いデータは返さない）。

### 暗号化・TEEの限界
- E2E暗号化やクライアント側暗号化は**保存時（at rest）と転送時（in transit）**の保護にはなる。しかし、LLMベンダーのモデルが平文を読む必要があるため、**LLMに渡す時点で平文が出る**。つまり「サーバー管理者（自分）やクラウド事業者から守る」効果はあっても、「LLMベンダーから守る」効果はない（推論）。
- TEE（confidential computing）はサーバー側の処理（検索や埋め込み生成）をホスティング事業者から守れる。しかし、推論ベンダー側の処理をTEE化するのは各ベンダーの提供次第（Q4のGapsを参照）。

### Inferences
- 実現可能性が最も高く効果も大きいのは、**「クライアント別capability＋感度ラベル＋書き込みのstaging承認＋記憶のprovenance隔離＋監査」**の組み合わせ。DPoPやmTLSは主要ホスト型クライアントが非対応とみられるため、現時点ではtailnet内の自前クライアント向けの追加策にとどまる。
- 「どのクライアントにも全データ」は、lethal trifectaの3要素をサーバー側から常に供給する設計であり、避けるべき。

### Gaps
- Cloudflare TunnelやAccessと、MCPのOAuth（Claudeのegress IPからのPRM/AS取得）の併用実績、つまりAccessのservice token方式とOAuthの両立の具体的な手順は未確認。
- 主要クライアントのDPoP対応は、確認できる資料が見つからなかった。

---

## Q4. プライバシー・法務：LLMベンダーへの送信後のデータ扱い、APPI

### Takeaway
コンテキストがクライアントに渡った時点で、**そのクライアント（ベンダー）の保持・学習ポリシーに従う**。消費者プラン（Claude Free/Pro/Max、ChatGPT Free/Plus/Pro）は設定次第で学習に使われ、保持期間も長い。API/商用は既定で学習せず、保持は30日程度。ZDRは個別契約が必要で、最新モデルでは制限がある。つまり個人サーバー側の対策とは別に、「どのクライアントのどのプランにどの感度のデータを出すか」をポリシー化する必要がある。

### Cited Findings
- Anthropic商用/API（2026年7月1日付ページ）: 「inputs and outputs on our backend within 30 days」で自動削除。チャット履歴を持つ製品（Claude for Work、Console）は削除するまで保持し、削除後30日以内にバックエンドから消去。利用規約違反で検知されたものは入出力を最大2年、分類スコアを最大7年保持。フィードバックは5年。ZDRは「when you and we have agreed otherwise」の例外として扱われる。**Covered Models**については「limited data retention and review」を要求している（期間は別記事） — [Anthropic Privacy Center: How long do you store my organization's data](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data)【本セッションで確認】
- 二次情報: 2026年6月9日以降、Covered Models（例: Claude Fable 5）はZDR契約顧客でも30日保持が必要とされる — [Standard Compute](https://standardcompute.com/llm-apis-that-dont-train-on-your-data), [WitnessAI](https://witness.ai/blog/ai-data-retention/)（二次資料。一次資料では「limited data retention」の文言のみ確認）
- Anthropic消費者向け: モデル改善設定がONなら学習に使われ、最大5年保持（de-identified）。OFFなら30日 — [Bento](https://heybento.ai/blog/does-chatgpt-claude-train-on-your-data), [mpgone](https://mpgone.com/does-anthropic-train-on-your-data-the-full-truth/)（二次資料）【一次資料（消費者向けプライバシーセンター）は未取得】
- OpenAI: 消費者向けChatGPT（Free/Plus/Pro）は「Improve the model for everyone」をOFFにしない限り学習に使われる。APIは2023年3月以降、既定で学習しない。不正利用監視のログは最大30日。ZDRは承認制で、対象エンドポイントが限られ、ステートフル機能は除外 — [Velus](https://www.velus.app/blog/data-retention-policies-compared), [ai-tldr](https://ai-tldr.dev/learn/llm-apis/api-basics/llm-api-data-privacy/)（二次資料）
- OpenAIは開発者に対し「ChatGPTユーザーの機微情報をMCPサーバーに保存しない」よう助言している — [OpenAI MCP docs](https://developers.openai.com/api/docs/mcp/)

### APPI（日本の個人情報保護法）に関する論点【未再確認・既有知識ベース】
- 自分自身の情報を自分で扱う限り、APPIの「個人情報取扱事業者」の義務は基本的にかからない（個人の私的利用）。ただし、メールやチャットには**第三者（相手方）の個人情報**が大量に含まれる。それを事業目的（業務利用、副業、チームでの共有）で外国の事業者（米国のLLMベンダー）に送る場合は、外国にある第三者への提供（法28条）、または委託として扱う整理、安全管理措置、要配慮個人情報（病歴など）の扱いが論点になる。個人情報保護委員会のガイドライン（外国にある第三者への提供編）や、生成AIサービス利用に関する注意喚起（2023年6月）を参照すべき — [PPC: 生成AIサービスの利用に関する注意喚起等](https://www.ppc.go.jp/news/careful_information/230602_AI_utilize_alert/)【URLは既知。本セッションで未取得】

### Inferences
- 業務データや第三者の個人情報を含むコンテキストを、**消費者プランのクライアントへ返すことは避けるべき**。サーバー側で「client_id → ベンダー/プラン種別」を持ち、学習ONの可能性があるクライアントには`confidential`以上を返さない、という制御が有効。ただしサーバー側からはクライアントのプラン設定を検知できないため、オーナーの自己申告に頼る設定になる。
- ZDRは個人ではまず取得できない。現実的な選択肢は、API経由の自前クライアント（例: 自前エージェント＋API）を「高感度データ用」に分けることと、消費者アプリでは学習OFFにすること。

### Gaps
- Google（Gemini consumer/API）の保持・学習ポリシー、Cursorのprivacy modeは今回未調査。
- Anthropic消費者向けの一次資料、Covered Modelsの正確な保持期間は未取得。
- APPIについて、2026年時点の改正（3年ごと見直しの反映状況）は未調査。

---

## Q5. 適用可能な設計パターン（CaMeL、dual-LLM、IFCなど）

### Takeaway
prompt injectionをモデルの頑健性で解決することは期待できない、というのが共通認識。適用できるのは**構造的に制約する設計パターン**。ただしCaMeLやdual-LLMは「エージェント（クライアント）側」の設計で、MCPサーバーはクライアントのLLMループを制御できない。個人サーバーで実装できるのは、**サーバー側のIFC（情報フロー制御）＝ラベル付きデータとケイパビリティ**、および**サーバー内部で非信頼コンテンツを処理する箇所（要約、記憶抽出など）でのdual-LLM/quarantine**。

### Cited Findings
- Willisonは、lethal trifectaの文脈で「design-patterns論文」（非信頼入力を処理した後のエージェントは、その入力が重大な行動を引き起こせないよう制約されるべき）とGoogle DeepMindのCaMeLを、有望な方向として挙げている — [Simon Willison: The lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)【本セッションで確認】
- CaMeL（DeepMind, 2025）: 特権LLMが信頼できるユーザー指示だけからプログラム（制御フロー）を生成し、非信頼データは隔離LLMが値として扱う。各値にcapability（出所と許可された送信先）を付け、ツール呼び出し時にポリシーで検査する — [arXiv 2503.18813 "Defeating Prompt Injections by Design"](https://arxiv.org/abs/2503.18813)【未再確認】
- 「Design Patterns for Securing LLM Agents against Prompt Injections」（2025年6月）: action-selector、plan-then-execute、LLM map-reduce、dual LLM、code-then-execute、context-minimizationの6パターン — [arXiv 2506.08837](https://arxiv.org/abs/2506.08837)【未再確認】
- Dual LLMパターン（Willison, 2023）: 特権LLMは非信頼テキストを直接見ず、隔離LLMの出力を変数参照（$VAR1）として扱う — [Simon Willison: The Dual LLM pattern](https://simonwillison.net/2023/Apr/25/dual-llm-pattern/)【未再確認】
- OWASP Top 10 for LLM Applications 2025（LLM01 Prompt Injection、LLM02 Sensitive Information Disclosure、LLM06 Excessive Agency など）とAgentic AI脅威分類（memory poisoning、tool misuse、privilege compromise）— [OWASP GenAI Security Project](https://genai.owasp.org/llm-top-10/)【未再確認】

### Inferences（個人コンテキストサーバーへの適用）
- **サーバー側IFC**: 各レコードに(感度, 出所)のラベルを付け、トークンにはクライアントの「クリアランス」を持たせる。高感度ラベルのデータを、「外部送信能力がある」と自己申告されたクライアントに返さない（コンテキストサーバーでのCaMeL的capabilityの簡易版）。
- **記憶書き込みのdual-LLM/quarantine**: 記憶の抽出や要約をサーバー内部のLLMで行う場合、third-partyコンテンツを処理するLLMには書き込みツールを与えず、構造化出力（スキーマ固定の候補）のみ返させる。確定はオーナー承認または決定的ルールで行う。
- **Context-minimization**: 検索結果は要約や抜粋に限定し、全文は明示要求とstep-upで返す。
- **Plan-then-execute（クライアント側）**: Claude Codeなどで高感度スコープを使うセッションでは、他の外部送信系MCPを無効化する運用ルールを設ける（サーバーからは強制できない）。
- 研究上は、確率的ガードレール（injection検知器）は補助にすぎず、主防御には構造的制約を置くべき、というのが一致した見解（Willisonの主張と整合）。

### Gaps
- CaMeLの2026年時点での実装や製品化の状況、MCPクライアント（Claude、ChatGPTなど）が内部でCaMeL的な仕組みを採用しているかは未確認。
- OWASP Agentic Top 10の2026年版の確定状況は未確認。
