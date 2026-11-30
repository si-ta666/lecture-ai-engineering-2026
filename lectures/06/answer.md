# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：通常のエージェント：search_materials,MCP経由のエージェント：glossary_search_glossary
- STEP 2 の [tool call]： glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  aws_aws___search_documentation({'search_phrase': 'Using versioning Amazon S3 developer guide', 'topics': ['general']})
- 気づき・疑問：MCPを利用することで、自作のサーバーだけでなく、公開されているサーバーや外部サービスのサーバーもエージェントから利用できることが分かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に server.tool()(tools.get_lecture_summary) を追加し、講義の要点を取得する関数をMCPサーバーに公開した。
- 結果：uv run python -m app.mcp_agent --list-tools で glossary_get_lecture_summary が表示された。また、第2回の内容を質問した際に、該当ツールが呼び出されることを確認した。uv run pytest -q では21件すべてのテストに合格した。
- 気づき・疑問：MCPサーバーに関数を登録することで、既存の関数をエージェントから利用できることが分かった。ツールの公開設定を追加するだけで、エージェント側のコードを変更せずに機能を拡張できる点が便利だと感じた。
