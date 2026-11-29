# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets overview'})

- 気づき・疑問：
  - aws の場合は、url を記載するだけで良く、command や args の記載が不要だった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

## 宿題

- 取り組んだレベル：発展
- やったこと：
  - Gemini CLI の MCP サーバー設定方法を公式ドキュメントで調べ、演習で使った app/mcp_servers.json と比較した。
- 結果：
  - 調べた日付：2026-11-30
  - 参照した公式ドキュメント：
    - MCP servers with Gemini CLI: https://geminicli.com/docs/tools/mcp-server/
    - Gemini CLI configuration: https://geminicli.com/docs/reference/configuration/

  | 調べること | 演習（app/mcp_servers.json） | Gemini CLI |
  |---|---|---|
  | 設定を書く場所 | app/mcp_servers.json の mcpServers に直接記述 | settings.json（~/.gemini/settings.json や .gemini/settings.json 等）の mcpServers に記述。gemini mcp add / list / remove などのコマンドでも管理可能 |
  | コマンドで起動する書き方 | command と args を記述（env も任意で対応） | Stdio 接続として command を指定し、任意で args（文字列配列）や env（オブジェクト）を記述 |
  | URL で接続する書き方 | url のみで Streamable HTTP に接続 | 通信方式でキーを区別し、SSE は url、Streamable HTTP は httpUrl を記述（リモート向けの OAuth 設定にも対応） |
  | 有効になる範囲 | このプロジェクトのみ | プロジェクト単位（.gemini/settings.json）とユーザー全体（~/.gemini/settings.json）を使い分け可能。さらにシステム全体の既定設定・管理者上書き設定を含めた4階層で優先順位が決まる |

- 気づき・疑問：
  - mcpServers の中にサーバー名を書き、ローカル起動は command と args で指定する基本構造は演習と Gemini CLI で共通していた。
  - 一方で、演習では外部サーバーへの接続を url だけで書いていたのに対し、Gemini CLI では SSE（url）と Streamable HTTP（httpUrl）でキーが分かれており、プロトコルの違いを明示する設計になっていた。
  - 設定ファイルがユーザー全体・プロジェクト単位・システム全体に分かれており、プロジェクト固有のツールと共通ツールを使い分けたり、組織単位で制御したりできる点がGemini CLI では工夫されていた。