識別子 の値を取り出す（「00000000」の部分）：UPDATE 対象テーブル名SET 識別子 = Mid([元のテキスト], Instr([元のテキスト], "=") + 1, Instr([元のテキスト], "、") - Instr([元のテキスト], "=") - 1)WHERE [元のテキスト] Like "=、*";

()内の番号 を取り出す（「9999999」の部分）：

UPDATE 対象テーブル名SET 括弧内番号 = Mid([元のテキスト], Instr([元のテキスト], "(") + 1, Instr([元のテキスト], ")") - Instr([元のテキスト], "(") - 1)WHERE [元のテキスト] Like "(";

SELECT[メモ] AS 元のテキスト,Mid([メモ], Instr([メモ], "=") + 1, Instr([メモ], "、") - Instr([メモ], "=") - 1) AS 識別子,Mid([メモ], Instr([メモ], "(") + 1, Instr([メモ], ")") - Instr([メモ], "(") - 1) AS 番号FROM顧客データWHERE[メモ] Like "=、" AND [メモ] Like "(*";

SELECT[メモ] AS 元のテキスト,Mid([メモ], Instr([メモ], "=") + 1, Instr([メモ], "、") - Instr([メモ], "=") - 1) AS 識別子,Mid([メモ], Instr([メモ], "(") + 1, Instr([メモ], ")") - Instr([メモ], "(") - 1) AS 番号INTO識別子抽出結果FROM顧客データWHERE[メモ] Like "=、" AND [メモ] Like "(*";