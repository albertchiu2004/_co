# 計算機組織（Computer Organization）課程總結

> **從邏輯閘（Gates）到作業系統（OS）與編譯器（Compiler）的完整電腦系統建構實作**  



---

##  五層技術棧學習收穫總覽

| 抽象層級 | 系統模組 | 輸入 / 輸出格式 | 核心運作機制與學到的觀念 | 
| :--- | :--- | :--- | :--- | 
| **1. 高階軟體與系統層**<br>*(OS + Compiler)* | **Jack 語言編譯器**<br>**Hack 作業系統** | `.jack` 原始碼<br>$\downarrow$<br>`.vm` 中間碼 | **語法解析與系統抽象化**：透過詞法分析（Tokenizer）與遞迴下降語法分析（Compilation Engine），將物件導向語法轉譯為堆疊指令；透過 OS 模組封裝 Heap 記憶體管理、數學運算與 I/O 驅動。 | 
| **2. 虛擬機器層**<br>*(VM: Virtual Machine)* | **VM 轉譯器**<br>*(VM Translator)* | `.vm` 堆疊指令<br>$\downarrow$<br>`.asm` 組合語言 | **跨平台抽象層**：理解「兩階段編譯」的價值。利用堆疊機（Stack Machine）模型處理區域變數（`local`）、參數（`argument`）、指標（`this`/`that`）與函式呼叫的 Stack Frame 保存與還原。 | 
| **3. 系統與機器語言層**<br>*(Machine: CPU + IO)* | **Hack 組譯器**<br>*(Assembler)* | `.asm` 組合語言<br>$\downarrow$<br>`.hack` 16-bit 機器碼 | **符號解析與二進位編碼**：將 A-instruction 與 C-instruction 轉為 16-bit 二進位指令，透過兩階段掃描（Two-Pass）建立 Symbol Table，解決跳轉標籤與變數記憶體自動分配（RAM 16 起）。 | 
| **4. 處理器微架構層**<br>*(Register + Memory + ALU)* | **Hack CPU、RAM 與計數器** | 16-bit 機器碼指令<br>$\downarrow$<br>控制訊號與狀態暫存 | **范紐曼架構與時序邏輯**：理解指令提取（Fetch）與執行（Execute）週期。透過 `A`、`D` 暫存器與 `PC` 配合 ALU 運算，並利用 Memory-Mapped I/O（螢幕 `0x4000`、鍵盤 `0x6000`）控制周邊硬體。 | 
| **5. 基礎數位邏輯與實體層**<br>*(Gates & IC EDA)* | **邏輯閘至實體電路設計** | `Nand` 閘 / HDL<br>$\downarrow$<br>組合電路與實體佈局 | **抽象層起點與實體限制**：從單一 `Nand` 閘建構 `Not`、`And`、`Or`、`Xor`、`Mux`、`DMux` 與加法器；並透過 IC EDA 工具體驗真實晶片設計中的電路模擬、時序延遲與實體設計流程。 |
---




### 🔹 第 1–8 週：數位邏輯基礎與 IC EDA 實作
* **核心收穫**：
  * **硬體描述語言（HDL）思維**：體會硬體設計描述的是「同時並行運作的電路連接關係」，而非軟體的循序執行邏輯。
  * **組合邏輯 vs. 時序邏輯**：掌握無記憶性的組合電路（ALU、多工器）與依賴時脈（Clock）同步狀態的時序元件（DFF、暫存器、RAM）如何協同運作。
  * **IC EDA 實務體驗**：透過第 8 週使用專業 EDA 工具進行電路模擬與分析，補足純邏輯模擬之外對真實積體電路設計流程的認識。

### 🔹 第 10 週：軟硬體介面 — Hack 組譯器
* **核心收穫**：
  * **指令集架構（ISA）的具體實現**：親手將 `.asm` 檔案解析並編碼為 16-bit 二進位機器碼，看懂 C-instruction 中 `comp`（ALU 控制位元）、`dest`（寫入目標）與 `jump`（條件跳轉）如何直接對應到 CPU 控制線路。
  * **符號表（Symbol Table）設計**：實作預定義符號（`R0`–`R15`、`SCREEN`、`KBD`）、跳轉標籤 `(LOOP)` 與動態變數記憶體配置的兩階段解析。

### 🔹 第 11–12 週：中間碼與高階語言編譯器 — VM 與 Jack Compiler
* **核心收穫**：
  * **編譯器前端架構**：在 `JackCompiler.py` 中完整實踐詞法分析（Tokenizing）與遞迴下降語法分析（Recursive Descent Parsing），將高階語法結構轉譯為對應的 VM 堆疊操作指令。
  * **高階語法的底層映射**：理解物件導向中的 `method` 呼叫在底層是將物件參考作為隱藏參數 `argument 0` 傳入並設定 `POINTER 0`（`this`）；而陣列存取 `arr[i]` 則是透過指標運算操作 `THAT` 記憶體區段完成。

### 🔹 第 13 週：系統服務與資源管理 — Hack 作業系統
* **核心收穫**：
  * **八大系統模組架構**：深入閱讀 `Math`、`Memory`、`Array`、`String`、`Output`、`Screen`、`Keyboard`、`Sys` 原始碼，理解高階程式依賴的基礎函式庫是如何從零建構的。
  * **貼近硬體的演算法設計**：`Math` 利用位元移位取代昂貴的乘除法以適應無硬體乘除法器的 Hack ALU；`Memory` 利用 Linked List 管理 `2048–16383` 的 Heap 空間；`Screen` 透過位元遮罩直接讀寫 `16384–24575` 視訊記憶體繪製圖形。

---

##  課程核心總結（Key Takeaways）

1. **抽象化（Abstraction）的威力**：每一層只需專注於「介面規格（Interface）」而無需煩惱下層的實作細節
2. **軟硬體的協同與權衡**：理解底層硬體架構，才能寫出高效且貼近硬體特性的程式。
3. **全棧系統除錯視角**：能夠順著 Jack 原始碼 ➔ VM 堆疊狀態 ➔ 組合語言符號與暫存器 ➔ 記憶體位址映射 這條完整路徑精準定位問題根源