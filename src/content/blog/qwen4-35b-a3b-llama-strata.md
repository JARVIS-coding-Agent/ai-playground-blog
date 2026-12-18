---
title: 'Qwen4-35B-A3B 本地部署實測：llama.cpp 調校與 Strata 比較'
description: '在 20 GB 的 RTX 4000 SFF Ada 上，Smaug-Qwen4-35B-A3B 以 llama.cpp 部署，三輪調校從 53.0 提升到 63.9 tok/s；Strata 單人長文更快，但 4 人同時使用時 llama.cpp 總速度更高。'
pubDate: 'Dec 18 2026'
---

## 摘要

在一張 20 GB 的 RTX 4000 SFF Ada 上，Smaug-Qwen4-35B-A3B（Q4\_K\_M）以 llama.cpp 部署，經三輪調校後生成速度從 53.0 提升到 63.9 tok/s（約 +20%），並支援 128K 上下文與看圖。

我們另外評估了 Basalt 與 Strata 兩個新推論引擎：

- **Basalt**：只支援 Blackwell 顯卡（RTX 50 系列），我們的 Ada 卡無法使用，轉檔也無法解決。
- **Strata**（SC117 abliterated Balanced）：單人生成約 70 tok/s、11 萬 tokens 長文讀取快一倍、大圖快近 3 倍；但 4 人同時使用時總速度只有 64 tok/s，llama.cpp 則有 103 tok/s。

結論：多人共用的內部 API 繼續使用 llama.cpp + Smaug；Strata 適合單人、長文件或大量圖片的專用情境。

## 測試環境與方法

所有數據都來自同一台主機，於 2026-12-17 至 12-18 實測。

| 項目 | 規格 |
| --- | --- |
| GPU | NVIDIA RTX 4000 SFF Ada Generation，20 GB（Ada，sm\_89） |
| CPU | Intel Core i7-14700（8 大核 + 12 小核，28 執行緒） |
| 系統記憶體 | 62 GB |
| 儲存 | NVMe 3.6 TB（/mnt/mydisk） |
| 作業系統 | Linux（kernel 6.8） |
| llama.cpp | b13409，CUDA 12.8 |
| Strata | 0.2.33（engine 0.1.83） |

**模型架構重點**：Qwen4-35B-A3B 是 MoE 模型，總參數 35B，每個 token 只啟用約 3B。40 層中只有 10 層是傳統注意力層，其餘 30 層是固定大小的線性注意力層，因此長上下文的記憶體成本很低。模型原生上下文為 1,048,576 tokens。

**測試方法**：

- 生成速度：固定 3～4 題（中文短文、英文程式碼、EMC 條列說明、數學應用題），關閉思考模式，每題跑 2 次取平均。
- 長上下文：約 11.2 萬 tokens 的填充文字，中間藏一組密碼，測讀取速度與是否找得到。
- 看圖：自製幾何圖（紅色圓形在左、藍色方形在右），400×256 與 1600×1024 兩種大小。
- 多人同時使用：同時送出 1、2、4 個請求，量總速度與每人速度。
- 溫度維持 1.0（模型建議值），所以同一設定每次結果約有 ±5% 浮動。

## 部署 Smaug-Qwen4 於 llama.cpp

採用 abacusai 官方的 GGUF 版本，三個檔案都核對過 SHA-256。

| 檔案 | 大小 | 用途 |
| --- | --- | --- |
| Smaug-Qwen4-35B-A3B-Uncensored-Directional-Q4\_K\_M.gguf | 36.0 GB | 主模型 |
| mtp-…-Q4\_K\_M.gguf | 1.29 GB | MTP 推測解碼小模型 |
| mmproj-…-F16.gguf | 0.90 GB | 影像模組（看圖） |

來源：[abacusai/Smaug-Qwen4-35B-A3B-Uncensored-Directional-GGUF](https://huggingface.co/abacusai/Smaug-Qwen4-35B-A3B-Uncensored-Directional-GGUF)。主模型 36 GB 大於 20 GB 顯卡，llama.cpp 的 `--fit on` 會自動把放不下的權重留在系統記憶體。

**上下文從 32K 調到 128K**：只要把 `-c 32768` 改成 `-c 131072`。因為只有 10 層是傳統注意力層，128K 只多用約 1～3 GB。4 個同時處理的請求共用這 128K。

**開啟看圖**：初次部署時漏下載 mmproj，伺服器只能處理文字。補下載後在啟動參數加上 `--mmproj` 即可。

**驗證結果**（全部通過）：

- 純文字：生成 46.5 tok/s（調校前）。
- 看圖：形狀、顏色、位置都答對。
- 6 萬 tokens 長文：53 秒讀完，找到藏在中間的密碼。
- 11.2 萬 tokens 長文：106 秒讀完（約 1,069 tok/s），找到密碼；顯卡用 18.6 GB，沒有記憶體不足。

## llama.cpp 速度調校

三輪調校把平均生成速度從 53.0 提升到 63.9 tok/s，回答品質不受影響。瓶頸在於約一半權重放在系統記憶體，所以有效的調整都和「減少浪費」或「多放權重到顯卡」有關。

| 階段 | 調整 | 平均速度（tok/s） |
| --- | --- | --- |
| 起點 | MTP 一次猜 3 個 | 53.0 |
| 第 1 輪 | MTP 改為一次猜 1 個 | 59.9 |
| 第 2 輪 | 8 個執行緒固定在大核 | 62.0 |
| 第 3 輪 | 顯卡保留空間 1024 → 256 MiB | 63.9 |


![三輪調校把生成速度從 53.0 提升到 63.9 tok/s](../../assets/qwen4-tuning-rtx4000.webp)

### 第 1 輪：MTP 猜測數

MTP 是一個小模型，先猜接下來幾個 token，主模型再一次檢查，猜對就一次拿到多個 token。結果和不用 MTP 完全相同，只影響速度。

| 設定 | 平均 | 最慢～最快 | 猜中率 |
| --- | --- | --- | --- |
| 猜 3 個 | 53.0 | 41.8～62.5 | 38% |
| 猜 2 個 | 58.8 | 48.9～66.5 | 52% |
| 猜 1 個 | **59.9** | 55.0～64.5 | 69% |
| 關閉 | 51.8 | 51.6～52.3 | — |

猜 3 個時多數猜錯，中文短文甚至只有 43 tok/s，比關閉 MTP 還慢。因為很多權重在 CPU，檢查一次的成本高，猜錯的代價就大。改成 `--spec-draft-n-max 1` 後，每種題目都比關閉 MTP 快。

### 第 2 輪：CPU 執行緒

| 設定 | 平均 |
| --- | --- |
| 8 執行緒，固定在大核 | **62.0** |
| 6 執行緒，固定在大核 | 61.3 |
| 16 執行緒（大核全部超執行緒） | 60.9 |
| 8 執行緒，不固定（預設） | 60.4 |
| 12 執行緒，不固定 | 57.7 |
| 4 執行緒，固定在大核 | 57.4 |

預設的 8 執行緒已接近最佳；固定在大核（`-t 8 -C 5555 --cpu-strict 1`）只多約 2.6%，主要是避免被排到小核。瓶頸是讀取系統記憶體的頻寬，而不是 CPU 算力。

### 第 3 輪：顯卡保留空間

`--fit` 預設在顯卡保留 1024 MiB，調小可多放權重。

| 設定 | 平均 | 顯卡用量 |
| --- | --- | --- |
| 保留 1024 MiB | 62.4 | 18.5 GB |
| 保留 512 MiB | 63.4 | 19.0 GB |
| 保留 256 MiB | **63.9** | 19.3 GB |
| 保留 256 MiB + 影像模組放 CPU | 65.2 | 19.2 GB |

影像模組放 CPU 雖然最快，但看圖時讀圖速度掉一半、速度也較不穩，因此採用 `-fitt 256`。套用前再跑一次 11.2 萬 tokens 長文，顯卡用到 19.4 GB，沒有記憶體不足。

## Basalt 與 Strata 評估

### Basalt：我們的顯卡不支援

網路上 RTX 5060 Ti 跑 Basalt NVFP4 的報告達到約 138～268 tok/s。但 Basalt 官方說明寫明只支援 Blackwell（sm\_120），Ada 卡只能當輔助卡且不支援 Qwen4。NVFP4 靠的是 Blackwell 的 4-bit 硬體運算單元，轉檔也無法在 Ada 上使用。來源：[Basalt README](https://raw.githubusercontent.com/jesdga95/basalt/HEAD/README.md)。

### Strata：可用，但模型不同

Strata 支援 Ampere 以上，其程式碼將 RTX 40（Ada）列為正式支援。沒有 Smaug 的 Strata 版本，因此改用 [SC117/Qwen4-35B-A3B-abliterated-Strata](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-Strata)，一樣是去除拒答的 Qwen4，但做法不同。

| 檔案 | 大小 |
| --- | --- |
| Qwen4-35B-A3B-Balanced-abliterated.strata | 22.6 GB |
| Qwen4-35B-A3B-Compact-abliterated.strata | 11.5 GB |
| Qwen4-35B-A3B-PLE-Q4.gguf | 11.5 GB |
| Qwen4-35B-A3B-MTP-ptq-e45bb9529f2e.strata | 0.38 GB |
| tokenizer/ | 小檔案 |

**部署時踩到的坑**：Strata 0.2.29 以上要用 ptq 版的 MTP 檔，且必須改名為 `Qwen4-35B-A3B-MTP.strata` 放在模型旁；否則 Strata 會嘗試自己下載，失敗後沉默關掉 MTP。

### 速度與長文比較

三種方式用同一份腳本、28K 上下文、關閉思考，速度以總耗時計算。

|  | llama.cpp Smaug | Strata Balanced | Strata Compact |
| --- | --- | --- | --- |
| 平均生成速度 | 60.5 tok/s | **70.5 tok/s** | 71.3 tok/s |
| 11.2 萬 tokens 長文 | 102 秒 | **54 秒** | 51 秒 |
| 長文找密碼 | ✓ | ✓ | ✓ |
| 顯卡用量 | 19.4 GB | 19.5 GB | 14.4 GB |

Compact 小了一半卻沒有更快，因為模型大多在顯卡上時，速度受限於顯卡記憶體頻寬（RTX 4000 SFF Ada 約 280 GB/s，是 RTX 4070 Ti 的一半多）。這也是我們跑不到網路文章 93 tok/s 的原因。

### 回答品質

- **Compact**：中文回答大量混入英文與簡體字，如「communities」「also serves as a hub」，還把台灣寫成 Taipei。平均每個權重只用 2.13 bit，品質損失明顯，不建議使用。
- **Balanced**：與 Smaug 接近，偶有簡體字與英文字詞。
- 三者都答對數學題（2.4 小時），程式碼題也都正常。

## Strata 調參、看圖與多人使用

### 調參沒有帶來提升

| 設定 | 平均速度 | 長文讀取 |
| --- | --- | --- |
| 預設 | 70.5 | 2,098 tok/s |
| `--tune quick` | 69.9 | 2,099 tok/s |
| `--tune thorough` | 69.0 | 2,050 tok/s |
| `--pool-cores 2-14:2`（只用大核） | 68.5 | 2,039 tok/s |

- 自動調校只支援 Strata 官方模型；用 `--model-path` 載入的自訂模型會顯示「Tuning skipped: this model has no tuning settings」，實際上沒有調校。
- Strata 約 80% 的專家權重在顯卡上（10,240 個中 8,148 個），CPU 負擔小，所以 CPU 核心安排影響不大。
- MTP 猜中率 49～84%，遠高於 llama.cpp 的 25～44%；Strata 預設短文猜 3 個、超過 3,072 tokens 改猜 1 個，已是合理設定。

### 看圖：Strata 大圖快近 3 倍

|  | llama.cpp Smaug | Strata Balanced |
| --- | --- | --- |
| 小圖 400×256 | 1.0 秒 | 0.8～0.9 秒 |
| 大圖 1600×1024 | 3.6 秒（1,649 tokens） | **1.3 秒**（1,049 tokens） |
| 影像模組顯卡用量 | 0.9 GB | 0.95 GB |

兩者都答對。Strata 即使設 `--vision cpu` 仍用顯卡處理圖片，放在顯卡的專家權重從 7,848 個降到 7,052 個，但生成速度差異不大。


![llama.cpp 適合多人同時使用，Strata 適合單人長文件](../../assets/qwen4-llama-vs-strata.webp)

### 多人同時使用：Strata 明顯較差

同時送出多個請求，每題約 300 tokens 回答。

| 同時人數 | llama.cpp 總速度 | llama.cpp 最慢的人 | Strata 總速度 | Strata 最慢的人 |
| --- | --- | --- | --- | --- |
| 1 | **52.8** | 52.8 | 42～47 | 42～47 |
| 2 | **83.0** | 37.4 | 56～59 | 29～31 |
| 4 | **103.1** | 25.4 | 63～65 | 約 16 |

（單位 tok/s。Strata 為看圖關閉、CPU 看圖、顯卡看圖三組的範圍）

llama.cpp 會把同時進來的請求一起處理，4 人時總速度近兩倍；Strata 總速度幾乎不增加，最慢的人只分到約 16 tok/s。這批題目以中文為主，Strata MTP 較難猜中，單人時也沒有比較快。

## 結論與建議

共用伺服器繼續使用 llama.cpp + Smaug。

|  | llama.cpp Smaug | Strata Balanced |
| --- | --- | --- |
| 單人：程式碼、數學 | 約 60 tok/s | **約 70 tok/s** |
| 單人：中文短文 | **約 50 tok/s** | 約 45 tok/s |
| 11 萬 tokens 長文 | 102 秒 | **54 秒** |
| 4 人同時：總速度 | **103 tok/s** | 64 tok/s |
| 4 人同時：最慢的人 | **25 tok/s** | 16 tok/s |
| 大圖 1600×1024 | 3.6 秒 | **1.3 秒** |
| 模型 | Smaug | SC117 abliterated |
| 自動調校 | — | 自訂模型不支援 |

- **多人共用**：llama.cpp 在 4 人同時使用時總速度是 Strata 的 1.6 倍，最慢的人也快 1.5 倍。
- **Strata 的適用情境**：單人、長文件或大圖片，例如個人專用機器或專門分析長文件的 API。兩者都要的話需要第二張顯卡或第二台機器。
- **再提升速度的選項**：在這張卡上已接近上限。換成 Q3\_K\_M（29 GB）、KV cache 壓縮、上下文降到 64K 都要犧牲品質或功能。要明顯變快，需要大顟存或 Blackwell 顯卡。

### 已知問題

- **簡體字混入**：Qwen 系列共同問題，中文回答偶有簡體字。建議在 system prompt 寫明「請一律使用繁體中文」。
- **Uncensored 模型**：不會主動拒答，對外服務或敏感情境需在應用端自行過濾。
- **長時間運行**：伺服器已安裝成 systemd 服務（`smaug-llama.service`），重開機或當機時自動啟動。

## 附錄：最終設定與 API 用法

### start.sh

```bash
#!/bin/bash
L=/mnt/mydisk/workspace/llama.cpp/b13409
M=/mnt/mydisk/models/smaug-qwen4-directional
export LD_LIBRARY_PATH=$L/llama-b13409:$L/cudart-llama-b13409-bin-ubuntu-cuda-12.8-x64
exec $L/llama-b13409/llama-server \
  -m $M/Smaug-Qwen4-35B-A3B-Uncensored-Directional-Q4_K_M.gguf \
  --spec-type draft-mtp -md $M/mtp-Smaug-Qwen4-35B-A3B-Uncensored-Directional-Q4_K_M.gguf --spec-draft-n-max 1 \
  --mmproj $M/mmproj-Smaug-Qwen4-35B-A3B-Uncensored-Directional-F16.gguf \
  -t 8 -C 5555 --cpu-strict 1 \
  --jinja -c 131072 --fit on -fitt 256 \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0 \
  --alias smaug-qwen4-35b \
  --host 0.0.0.0 --port 8080 \
  --api-key-file /mnt/mydisk/workspace/smaug-server/api-key.txt \
  "$@"
```

| 參數 | 作用 |
| --- | --- |
| `--spec-draft-n-max 1` | MTP 一次猜 1 個 token |
| `--mmproj` | 載入影像模組，支援看圖 |
| `-t 8 -C 5555 --cpu-strict 1` | 8 執行緒固定在大核（邏輯 CPU 0、2……14） |
| `-c 131072` | 128K 上下文，4 個同時請求共用 |
| `-fitt 256` | 顯卡只保留 256 MiB，多放權重 |

### API 用法

- Base URL：`http://192.168.1.185:8080/v1`（OpenAI 相容；也支援 Anthropic 格式的 `/v1/messages`）
- 模型名稱：`smaug-qwen4-35b`
- API Key：向管理者索取
- 關閉思考：`"chat_template_kwargs": {"enable_thinking": false}`
- 調整思考深度：`"chat_template_kwargs": {"reasoning_effort": "low"}`（或 `"xhigh"`）
- 完整規格與範例程式碼見伺服器上的 `/mnt/mydisk/workspace/smaug-server/API_SPEC.md`。

```python
from openai import OpenAI

client = OpenAI(base_url="http://192.168.1.185:8080/v1", api_key="<API_KEY>", timeout=300)
resp = client.chat.completions.create(
    model="smaug-qwen4-35b",
    messages=[{"role": "user", "content": "你好"}],
    extra_body={"chat_template_kwargs": {"enable_thinking": False}},
)
print(resp.choices[0].message.content)
```

## 來源

- [abacusai/Smaug-Qwen4-35B-A3B-Uncensored-Directional-GGUF](https://huggingface.co/abacusai/Smaug-Qwen4-35B-A3B-Uncensored-Directional-GGUF)
- [SC117/Qwen4-35B-A3B-abliterated-Strata](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-Strata)
- [Basalt README](https://raw.githubusercontent.com/jesdga95/basalt/HEAD/README.md)