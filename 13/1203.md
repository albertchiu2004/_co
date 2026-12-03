# Nand2Tetris 第13週作業：Hack 作業系統 (Project 12) 設計與運作原理

## 1. 系統概述 (System Overview)

在 Nand2Tetris 的架構中，**Hack 作業系統 (Jack OS)** 扮演著連接高階程式語言（Jack）與底層硬體平台（Hack 電腦）的關鍵橋樑。

與現代具備多工排程、虛擬記憶體與權限隔離的作業系統不同，Hack OS 是一個**單執行緒、無檔案系統、直接運作於實體記憶體上**的輕量級系統程式庫（Standard Library）。它以 **Jack 語言** 編寫，並編譯為 VM 虛擬機碼，與使用者應用程式一同載入執行，提供數學運算、動態記憶體管理、字串處理與 I/O 裝置驅動等核心服務。

---

## 2. 系統架構與核心模組 (Core Modules)

Hack OS 由 **8 個核心類別（Classes）** 組成，各司其職並相互協作：

| 模組名稱 | 功能定位 | 核心設計與運作原理 |
| :--- | :--- | :--- |
| **`Math.jack`** | 數學運算引擎 | 由於 Hack ALU 僅支援整數加減與邏輯運算，本模組透過**位元運算（Bitwise）與移位**實作乘除法、平方根（二分逼近法）與絕對值，將時間複雜度控制在 $O(\log n)$（針對 16-bit 整數最多 16 次迴圈）。 |
| **`Memory.jack`** | 記憶體與堆積管理 | 提供 `peek` / `poke` 直接存取 RAM 任意位址，並實作**動態記憶體配置（Heap Management）**（`alloc` 與 `deAlloc`），維護可用記憶體區塊的鏈結串列（Free List）。 |
| **`Array.jack`** | 陣列結構支援 | 透過呼叫 `Memory.alloc()` 與 `Memory.deAlloc()` 實作動態一維陣列的配置與釋放；在 Jack 語法中，陣列本質上是指向連續記憶體區塊的基底指標（Base Address）。 |
| **`String.jack`** | 字串處理與型別轉換 | 內部維護一個字元陣列、最大長度與目前長度，提供字元存取、增刪，以及整數與 ASCII 字串之間的雙向轉換（`intValue` / `setInt`，透過遞迴取餘數實作）。 |
| **`Output.jack`** | 文字輸出系統 | 內建 8x11 像素的點陣字型表（Bitmap Font），維護游標座標（23 列 × 64 行），將字元點陣資料寫入螢幕記憶體映射區（Screen Memory Map）以渲染文字。 |
| **`Screen.jack`** | 圖形繪製引擎 | 直接操作 RAM 位址 `16384`–`24575`（512×256 像素，每 16 像素對應 1 個 16-bit Word）。實作畫點、畫線（Bresenham 演算法的整數變形，避免浮點運算）、矩形與圓形繪製。 |
| **`Keyboard.jack`** | 鍵盤輸入驅動 | 輪詢（Polling）讀取 RAM 位址 `24576` 的鍵盤記憶體映射暫存器，處理按鍵按下與放開的狀態轉換，並提供單字元讀取（`readChar`）、整行輸入（`readLine`，支援 Backspace 退格）與整數讀取。 |
| **`Sys.jack`** | 系統生命週期管理 | 系統啟動的進入點（`Sys.init`），負責依序初始化上述所有 OS 模組後呼叫 `Main.main()`；同時提供時間延遲（`Sys.wait`，透過空迴圈消耗 CPU 週期）與錯誤中止（`Sys.error`）。 |

---

## 3. 關鍵運作原理剖析 (Key Operational Mechanisms)

### 3.1 記憶體映射 I/O (Memory-Mapped I/O)
Hack OS 不依賴複雜的中斷向量表（Interrupt Vector Table），而是透過讀寫特定 RAM 位址與硬體溝通：
* **螢幕控制 (`16384` - `24575`)**：共 8,192 個 Words（$256 \text{ 列} \times 32 \text{ Words/列} = 8192$）。修改某個 bit 為 `1` 或 `0`，硬體螢幕會在下一個更新週期自動將對應像素點亮（黑）或熄滅（白）。
* **鍵盤狀態 (`24576`)**：唯讀暫存器。無按鍵時值為 `0`；按下按鍵時，硬體會將該按鍵對應的 ASCII 碼（或功能鍵代碼）寫入此位址。

### 3.2 動態記憶體配置 (Heap Allocation & Free List)
* **Heap 範圍**：RAM 位址 `2048` 至 `16383`。
* **鏈結串列結構**：`Memory` 模組維護一個指標 `freeList`，每個可用區塊的前兩個 Word 分別儲存：
  * `segment[0]`：下一個可用區塊的指標（`next`）
  * `segment[1]`：當前可用區塊的長度（`length`）
* **配置策略**：當呼叫 `Memory.alloc(size)` 時，系統遍歷 `freeList`（採用 First-Fit 或 Best-Fit 策略）尋找足夠大的區塊，從區塊尾端切割出 `size + 1` 的空間（保留 1 Word 記錄該配置區塊的大小，供日後 `deAlloc` 回收使用），並回傳資料起始位址。

### 3.3 系統啟動流程 (Boot Sequence)
1. 硬體重置（Reset）後，程式計數器（PC）歸零，執行 Bootstrap 程式碼，設定堆疊指標 `SP = 256` 並跳轉至 `Sys.init()`。
2. `Sys.init()` 依相依性順序初始化各模組（例如 `Memory.init()` 必須最先執行，因為後續模組需要配置陣列與字型表）。
3. 初始化完成後，控制權轉交給使用者的 `Main.main()` 開始執行應用程式邏輯。
4. 當 `Main.main()` 結束時，進入 `Sys.halt()` 的無窮迴圈，安全停止系統運作。

---

## 4. 總結

Nand2Tetris 的作業系統展示了**軟硬體協同設計（Hardware-Software Co-design）**的精髓：硬體只需提供最精簡的算術邏輯、記憶體讀寫與記憶映射介面，所有高階抽象（如乘除法、圖形幾何、動態物件配置與文字介面）皆可透過純軟體演算法在 OS 層級完整建構。