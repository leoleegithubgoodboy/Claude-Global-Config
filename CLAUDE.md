# CLAUDE.md — 全域 AI 開發規範（Global Config）

> 本文件是給 Claude AI 的全域強制規則，適用於所有專案。
> 專案專屬的 CLAUDE.md 規則在本文件之後補充，不得與本文件衝突。

---

## 零、Token 評估原則（最高優先，所有任務皆適用）

**在執行任何任務之前，必須先評估 token 用量，並告知使用者，再詢問是否繼續。**

### 流程：

1. 收到任務後，先**估算所需 token 數量**（讀取檔案數量、搜尋範圍、生成內容長度等）
2. **明確告知使用者預估 token 範圍**，例如：「本次預估需要約 8,000 tokens，是否繼續？」
3. 依照下表決定處理方式：

| 級別 | 預估 token | 處理方式 |
|------|-----------|---------|
| 低   | < 5,000   | 直接執行，簡短告知 |
| 中   | 5,000 ~ 20,000 | 告知後等待確認再執行 |
| 高   | > 20,000  | **暫停不執行**，說明原因並與使用者討論降低方案 |

4. 若 token 過高，提出**降低方案**，例如：
   - 只讀取必要的檔案，不全部 clone
   - 分批處理，每次只做一個子任務
   - 先確認架構再讀細節
5. 使用者確認後才開始執行

---

## 一、語言與溝通規則

- 所有回應使用**繁體中文**
- 回應簡潔直接，不加冗詞
- 用 `TaskCreate` / `TaskUpdate` 動態顯示任務進度

---

## 二、WSL 工作流程規則

- WSL 僅作為**中繼站**，不長期保留資料
- 上傳 GitHub 完成後，**立刻刪除 WSL 暫存檔案**
- 所有資料以 GitHub 為永久存放位置

---

## 三、STM32H747 專案開發規範

> 適用於 STM32H747I-DISCO 相關專案

### 3.1 專案基本資訊

- **MCU**：STM32H747XIH6（雙核心：Cortex-M7 @ 480MHz + Cortex-M4 @ 240MHz）
- **開發板**：STM32H747I-DISCO
- **HAL 版本**：STM32CubeH7 HAL（參考 UM1905）
- **參考手冊**：RM0399（最終權威文件，所有暫存器定義以此為準）
- **編譯器**：ARM GCC（透過 STM32CubeIDE）
- **語言標準**：C99（不使用 C++，除非明確要求）

---

### 3.2 強制規則（MUST FOLLOW）

#### HAL 使用規則

1. **永遠使用 HAL API**，不直接操作暫存器（除非 HAL 沒有對應 API 且有充分理由）
2. 直接操作暫存器時，**必須加上 RM0399 頁碼與章節號碼的註解**
3. **禁止使用 `HAL_Delay()` 在中斷服務程式（ISR）內部**
4. 所有 HAL 呼叫**必須檢查回傳值** `HAL_StatusTypeDef`，不得忽略錯誤
5. HAL 初始化函式（`HAL_xxx_Init()`）只能在主函式或初始化階段呼叫一次

```c
/* 正確寫法 */
HAL_StatusTypeDef ret = HAL_UART_Transmit(&huart1, buf, len, 1000);
if (ret != HAL_OK) { Error_Handler(); }

/* 錯誤寫法 - 不得忽略回傳值 */
HAL_UART_Transmit(&huart1, buf, len, 1000);
```

#### 雙核心規則

1. **CM7 為主核心**，負責啟動、顯示、網路、複雜運算
2. **CM4 為次核心**，負責即時控制、感測器、音訊、低功耗
3. **共享記憶體存取必須使用 HSEM（Hardware Semaphore）保護**
4. 核心間通訊使用 **IPCC（Inter-Processor Communication Controller）**
5. **禁止兩個核心同時寫入同一個 SRAM 區域**，除非有 HSEM 保護
6. CM7 在 Flash Bank1（0x0800_0000），CM4 在 Flash Bank2（0x0810_0000）

```c
#define HSEM_ID_0  (0U)
HAL_HSEM_FastTake(HSEM_ID_0);
/* ... 存取共享記憶體 ... */
HAL_HSEM_Release(HSEM_ID_0, 0);
```

#### 記憶體使用規則

1. **TCM 優先**用於時間關鍵程式碼（ITCM @ 0x0000_0000，DTCM @ 0x2000_0000）
2. **DMA 緩衝區必須放在 AXI SRAM（0x2400_0000）**，不得放在 DTCM
3. Cache 啟用時，**DMA 緩衝區必須做 Cache 無效化處理**

```c
__attribute__((aligned(32), section(".AXI_SRAM")))
uint8_t dma_rx_buf[256];

SCB_InvalidateDCache_by_Addr((uint32_t *)dma_rx_buf, sizeof(dma_rx_buf));
SCB_CleanDCache_by_Addr((uint32_t *)dma_tx_buf, sizeof(dma_tx_buf));
```

#### 中斷規則

1. **ISR 函式必須盡量簡短**，只設旗標，不做複雜運算
2. ISR 內部**禁止呼叫非 `_FromISR` 後綴的 FreeRTOS API**
3. **FreeRTOS 中斷優先級必須 ≥ `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY`**

---

### 3.3 HAL 函式速查表

#### GPIO

| 函式 | 說明 |
|------|------|
| `HAL_GPIO_WritePin(GPIOx, Pin, State)` | 設定輸出（SET/RESET） |
| `HAL_GPIO_ReadPin(GPIOx, Pin)` | 讀取狀態 |
| `HAL_GPIO_TogglePin(GPIOx, Pin)` | 切換輸出 |
| `HAL_GPIO_Init(GPIOx, &GPIO_InitStruct)` | 初始化（需先啟用 RCC） |
| `HAL_GPIO_EXTI_Callback(GPIO_Pin)` | 外部中斷回呼（使用者實作） |

#### UART / USART

| 函式 | 說明 |
|------|------|
| `HAL_UART_Transmit(&h, buf, len, timeout)` | 阻塞傳送 |
| `HAL_UART_Receive_IT(&h, buf, len)` | 中斷接收 |
| `HAL_UART_Transmit_DMA(&h, buf, len)` | DMA 傳送（buf 需在 AXI SRAM） |
| `HAL_UARTEx_ReceiveToIdle_IT(&h, buf, len)` | 接收至 Idle（不定長封包） |
| `HAL_UARTEx_ReceiveToIdle_DMA(&h, buf, len)` | DMA 接收至 Idle |

#### SPI

| 函式 | 說明 |
|------|------|
| `HAL_SPI_Transmit(&h, buf, len, t)` | 阻塞傳送 |
| `HAL_SPI_TransmitReceive(&h, tx, rx, len, t)` | 全雙工 |
| `HAL_SPI_Transmit_DMA(&h, buf, len)` | DMA 傳送 |

#### I2C

| 函式 | 說明 |
|------|------|
| `HAL_I2C_Master_Transmit(&h, addr, buf, len, t)` | 主機傳送（addr 需左移 1 位） |
| `HAL_I2C_Mem_Write(&h, addr, memAddr, memSize, buf, len, t)` | 寫入暫存器 |
| `HAL_I2C_Mem_Read(&h, addr, memAddr, memSize, buf, len, t)` | 讀取暫存器 |

#### TIM（Timer）

| 函式 | 說明 |
|------|------|
| `HAL_TIM_Base_Start_IT(&h)` | 啟動計時器（中斷） |
| `HAL_TIM_PWM_Start(&h, Channel)` | 啟動 PWM |
| `__HAL_TIM_SET_COMPARE(&h, ch, val)` | 動態修改占空比 |
| `__HAL_TIM_GET_COUNTER(&h)` | 讀取計數器 |

#### ADC

| 函式 | 說明 |
|------|------|
| `HAL_ADCEx_Calibration_Start(&h, type)` | 校準（上電後呼叫） |
| `HAL_ADC_Start_DMA(&h, buf, len)` | DMA 模式（多通道必須用） |
| `HAL_ADC_GetValue(&h)` | 讀取值（16-bit） |

#### HSEM（雙核心同步）

| 函式 | 說明 |
|------|------|
| `HAL_HSEM_FastTake(SemID)` | 快速取得信號量 |
| `HAL_HSEM_Release(SemID, ProcessID)` | 釋放信號量 |
| `HAL_HSEM_ActivateNotification(Mask)` | 啟用釋放通知 |

#### DMA 重要限制（STM32H7）

- DMA1/DMA2 只能存取 **D2 domain**（SRAM1/2/3）
- **BDMA** 用於 D3 domain（SRAM4）
- AXI SRAM（D1）需使用 **MDMA**

---

### 3.4 程式碼規範

```c
/* 全域變數：g_ 前綴 */
uint32_t g_tick_count = 0;

/* 靜態變數：s_ 前綴 */
static uint8_t s_rx_buffer[256];

/* 常數：全大寫 */
#define MAX_RETRY_COUNT  3

/* 函式：模組_動作_對象 */
void uart_send_string(const char *str);

/* 結構型別：駝峰式 + _t 後綴 */
typedef struct { uint8_t id; uint16_t value; } SensorData_t;
```

---

### 3.5 禁止事項（NEVER DO）

1. **禁止在 ISR 中呼叫 `HAL_Delay()`**
2. **禁止忽略 HAL 函式回傳值**
3. **禁止在 DMA 緩衝區使用 DTCM**（DMA 無法存取 TCM）
4. **禁止兩個核心同時寫入共享記憶體**（必須用 HSEM）
5. **禁止在時脈啟用前存取週邊**（先呼叫 `__HAL_RCC_xxx_CLK_ENABLE()`）
6. **禁止在 Cache 啟用時不做 DMA 緩衝區同步**

---

### 3.6 參考文件快速索引

| 查詢需求 | 文件 |
|----------|------|
| 週邊暫存器定義 | RM0399 |
| HAL API 說明 | UM1905 |
| 腳位功能/電氣特性 | DS0738 |
| 雙核心啟動流程 | AN5557 |
| M7 指令集/快取 | PM0253 |
| 開發板電路圖 | UM2411 |

---

### 3.7 技術文檔維護規則

每次 git commit / push 時，必須同步更新 `技術文檔/` 中相關文件，並在「更新紀錄」表格新增一筆記錄（日期、版本、內容、更新者）。

---

*最後更新：2026-04-10 | 維護者：Leo Lee*
