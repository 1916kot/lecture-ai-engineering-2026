# 第6回 解答

## 演習

- STEP 1 のツールの名前：
  glossary_search_glossary
- STEP 2 の [tool call]：
  [tool call] glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
  [tool call] fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  [tool call] aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})

  [tool call] aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning Amazon S3'})
- 気づき・疑問：
  MCPを利用することで、設定ファイルに接続先を追加するだけで、外部のツールをエージェントから利用できることが分かった。また、コマンドでサーバーを起動する方法と、URLを用いて外部のサーバーに接続する方法の違いを理解できた。

## 宿題

- 取り組んだレベル：基礎
- やったこと：
  app/mcp_server.py に server.tool()(tools.get_lecture_summary) を追加し、講義の概要を取得するツールを公開した。
- 結果：
  ツールの一覧に glossary_get_lecture_summary が追加され、モデルから利用できるツールが合計8個になった。「第2回では何を学びますか？」という質問に対して、glossary_get_lecture_summary({'lecture': 2}) が呼び出され、ファインチューニングやLoRAについての回答が得られた。また、pytestを実行した結果、21 passed in 4.58sと表示され、すべてのテストが成功した。
- 気づき・疑問：
  エージェント側のコードを変更せず、サーバー側に1行追加するだけで新しいツールを利用できたことが印象に残った。MCPを利用することで、複数のエージェントで同じツールを共有でき、開発や保守の効率化につながると感じた。今後は、自分で作成したツールもMCPサーバーを通して利用してみたい。