# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を1行追加し、既存の講義要約関数を MCP ツールとして公開した。
- 結果：`--list-tools` で、既存の `glossary_search_glossary` と追加した `glossary_get_lecture_summary` の2件が表示された。「第2回では何を学びますか？」を検証用モデルに渡し、`[tool call]   glossary_get_lecture_summary({'lecture': 2})` が記録され、第2回「ファインチューニングとLoRA」の要点が MCP 経由で返ることを確認した。`uv run --frozen pytest -q` は21件すべて通過した。`GEMINI_API_KEY` が未設定のため、Gemini が自動でツールを選ぶかは未確認。
- 気づき・疑問：エージェントは起動時にサーバーからツール一覧を取得するため、サーバーに1行登録するだけで、新しいツール名と整数引数 `lecture` がエージェントの一覧に反映された。
