## 宿題

- 取り組んだレベル：基礎
- やったこと：
  - サーバー側の app/mcp_server.py の TODO の下に `server.tool()(tools.get_lecture_summary)` を1行書き足し、get_lecture_summary を公開した
  - エージェント側（app/mcp_agent.py、app/mcp_servers.json）は変更していない
- 結果：
  - git diff：変更は app/mcp_server.py の1行だけ
  - --list-tools：tools が 7 → 8 に増え、`[glossary_get_lecture_summary]` が一覧に表示された
  - --trace "第2回では何を学びますか？"：
    - 追加前：`[tool call]   glossary_search_glossary({'query': '第2回'})`（用語集を「第2回」で検索し、LoRA などの用語から回答していた）
    - 追加後：`[tool call]   glossary_get_lecture_summary({'lecture': 2})`（第2回の要点を直接取得し、ねらい・SFT・LoRA・演習まで含む回答になった）
  - pytest：21 passed
- 気づき・疑問：
  - ツール名の `glossary_` は、サーバー名（aie2026-glossary）ではなく、mcp_servers.json のキー "glossary" をエージェントが付けたもの。複数のサーバーに同じ名前のツールがあっても衝突しないように、接続先ごとに区別していると考えた
  - エージェントは起動のたびにサーバーへツール一覧を問い合わせるため、サーバー側に1行足すだけで、エージェントを変えずにツールが増え、質問で使われた
  - モデルはコードではなく、ツールの名前・docstring・型ヒントを見てツールを選ぶ。追加前は、手元にある search_glossary で「第2回」を検索して答えていた。追加後は、回の番号（int）を受け取って要点を返す get_lecture_summary の方が質問に合うと判断し、こちらを選んだ。選択肢が増えると、回答の中身も変わった
  - 最初は書き足した行が保存されていなかったが、pytest は通っていたため気づけなかった。テストはツールが公開されているかまでは確かめていない。`--list-tools` で一覧を見て確かめることが必要だった