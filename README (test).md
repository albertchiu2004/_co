# 計算機組織（Computer Organization）期末作業核查表

本儲存庫整理「計算機組織（Computer Organization）」課程（Nand2Tetris 實作專案）第 10 週至第 14 週之作業繳交紀錄與對應程式碼連結。

## 作業繳交核查總表

| 第幾週 | 習題內容 | 有上課且準時繳交 | 補交且附上請假證明 | 作業連結 |
| --- | --- | :---: | :---: | --- |
| 第 10 週 | 寫出 nand2tetris 的組譯器 | V |  | [week10](https://github.com/albertchiu2004/_co/tree/main/week10) |
| 第 11 週 | 寫出 nand2tetris 的虛擬機 |  |  | 從缺 |
| 第 12 週 | 寫出 nand2tetris 的 jack 語言編譯器 | V |  | [12/JackCompiler.py](https://github.com/albertchiu2004/_co/blob/main/12/JackCompiler.py) / [11](https://github.com/albertchiu2004/_co/tree/main/11) |
| 第 13 週 | nand2tetris 的 README | V |  | [13](https://github.com/albertchiu2004/_co/blob/main/13) |
| 第 14 週 | 為課程做總結 | V |  | [14](https://github.com/albertchiu2004/_co/tree/main/14) |

## 各週作業專案說明

- **第 10 週 — Hack 組譯器（Hack Assembler）**：使用 Python 3 實作兩階段掃描組譯器（包含 `HackAssembler.py`、`Parser.py`、`Code.py`、`SymbolTable.py`），將 `.asm` 組合語言轉換為 16-bit 二進位 `.hack` 機器碼。
- **第 11 週 — 虛擬機轉譯器（VM Translator）**：本週作業從缺。
- **第 12 週 — Jack 語言編譯器（Jack Compiler）**：在 `JackCompiler.py` 中實作詞法分析（`JackTokenizer`）、符號表（`SymbolTable`）、VM 寫入器（`VMWriter`）與遞迴下降語法分析（`CompilationEngine`），將 `.jack` 原始碼編譯為 `.vm` 中間碼。
- **第 13 週 — Hack 作業系統說明文件**：整理並撰寫 Hack OS 八大系統模組（`Math`、`Memory`、`Array`、`String`、`Output`、`Screen`、`Keyboard`、`Sys`）相關說明。
- **第 14 週 — 課程學習總結**：彙整從邏輯閘、處理器架構、組譯器、VM 轉譯器、編譯器至作業系統的五層技術棧學習收穫。
