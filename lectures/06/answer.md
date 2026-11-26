
# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：

  従来のエージェント：
  `search_materials`

  MCPサーバー経由のエージェント：
  `glossary_search_glossary`

  従来のエージェントでは関数を直接登録していたが、
  MCP方式ではサーバーからツールを取得している。
  どちらもモデルにはツール名・説明文・引数が渡されることを確認した。

- STEP 2 の [tool call]：

  ```text
  [tool call]   glossary_search_glossary({'query': '3レベル'})
  ```

  「AIE2026の講座の宿題にある『3レベル』とは何ですか？」
  という質問を実行した。

  用語集MCPサーバーから「宿題の3レベル」が取得され、
  基礎・実装・発展の3段階について回答できた。

  入力715トークン、出力130トークン、
  モデル応答2回だった。

- STEP 3 の [tool call]：

  ```text
  [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  ```

  `app/mcp_servers.json` にfetchサーバーを追加し、
  MCPの公式サイトの冒頭を日本語で要約させた。

  Webページの取得に成功し、MCPがAIと外部システムを
  標準化された方法で接続する仕組みであることを説明できた。

  入力2,230トークン、出力117トークン、
  モデル応答2回だった。

- STEP 4 の [tool call]：

  ```text
  [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
  [tool call]   aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets overview', 'topics': ['general']})
  [tool call]   glossary_search_glossary({'query': 'S3'})
  ```

  `app/mcp_servers.json` にAWS Knowledge MCP Serverを追加し、
  外部サーバーにURLで接続した。

  AWSのドキュメント検索ツールが2回呼び出され、
  Amazon S3のバージョニングについて回答できた。

  また、用語集ツールも1回呼び出されたが、
  「S3」は登録されていなかった。

  入力15,959トークン、出力176トークン、
  モデル応答4回だった。

- 気づき・疑問：

  MCPを使用することで、ツールの実装とエージェントを
  分離し、設定ファイルから利用するツールを追加できることを学んだ。

  今回は、自作の用語集サーバー、公開されているfetchサーバー、
  AWSが提供する外部サーバーの3種類を利用できた。

  特に、ローカルで起動するサーバーと外部のURLに接続する
  サーバーを、共通の仕組みで扱える点が印象的だった。

  一方、STEP 4ではAWSの質問に対して用語集も呼び出された。
  複数のMCPサーバーを接続した場合、モデルが必ずしも
  最適なツールだけを選択するとは限らないことが分かった。

  今後は、ツールの説明文や公開範囲を工夫することで、
  不要なツール呼び出しを減らせるか検証したい。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎

- やったこと：

  `app/mcp_server.py` に以下の1行を追加し、
  `get_lecture_summary` をMCPサーバーのツールとして公開した。

  ```python
  server.tool()(tools.get_lecture_summary)
  ```

  エージェント本体の `app/mcp_agent.py` と
  接続設定の `app/mcp_servers.json` は、
  宿題のためには変更していない。

  MCPサーバー側の変更だけでツール一覧が更新され、
  新しい機能を利用できるか検証した。

- 結果：

  `uv run python -m app.mcp_agent --list-tools` を実行したところ、
  `glossary_get_lecture_summary` が追加されていることを確認した。

  公開されているツールは合計8個となり、
  新しいツールには整数型の `lecture` 引数が定義されていた。

  続いて「第2回では何を学びますか？」と質問したところ、
  以下のツール呼び出しが記録された。

  ```text
  [tool call]   glossary_get_lecture_summary({'lecture': 2})
  ```

  ツールから第2回「ファインチューニングとLoRA」の概要が返され、
  事前学習とファインチューニングの違い、SFT、PEFT、
  LoRAの仕組みや演習内容について回答できた。

  実行結果：
  - 入力トークン：5,942
  - 出力トークン：205
  - モデル応答回数：2回

  また、以下のコマンドでテストを実施した。

  ```bash
  uv run pytest -q
  ```

  結果：

  ```text
  21 passed in 2.85s
  ```

  すべてのテストが成功し、追加後も既存の機能に
  問題が生じていないことを確認できた。

- 気づき・疑問：

  MCPサーバー側にツールを1つ追加するだけで、
  エージェント本体を変更せずに利用可能な機能が
  増えることを実際に確認できた。

  ツールの実装と利用側を分離することで、
  複数のエージェントから共通機能を利用でき、
  保守や機能拡張が容易になると理解した。

  一方、今回の構成では複数のMCPサーバーから
  合計8個のツールが公開されていた。
  ツール数が増えると、モデルが適切なツールを
  選択できるかという問題も重要になると感じた。

  今後は、必要なツールだけを公開する仕組みや、
  ツールの説明文を改善することで、
  呼び出しの正確性と処理効率を向上させたい。
