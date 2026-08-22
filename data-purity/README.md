# Data Purity / 資料純度

## Industrial AI Must Take Data Lineage Seriously

## 工業人工智慧必須正視資料血統

> **Value is not data. Data is not evidence.**  
> **數值不等於資料，資料不等於證據。**

This publication argues that industrial data must not be treated as equivalent merely because it can be normalized into the same `timestamp + tag + value` schema. Every record used by AI should disclose its equipment identity, channel identity, time semantics, acquisition state, source path, configuration version, transformation history, and replay conditions.

本論文主張：不同通訊協議、採集路徑與系統層級所產生的工業資料，不能因為最後被整理成相同的 `timestamp＋tag＋value` 格式，就被當作同等證據餵給AI。每一筆進入AI的資料，都應說明設備身分、通道身分、時間語義、採集狀態、來源路徑、組態版本、轉換歷程與可重放條件。

## Read and Download / 閱讀與下載

**Version 2.2 · Published August 2026 / 2026年8月發布**

| Language / 語言 | Searchable Markdown / 線上全文 | PDF | Editable DOCX / 可編輯Word |
|---|---|---|---|
| 繁體中文 | [Read online](./Data_Purity_Industrial_AI_Lineage_v2.2_ZH-TW.md) | [Download](./Data_Purity_Industrial_AI_Lineage_v2.2_ZH-TW.pdf) | [Download](./Data_Purity_Industrial_AI_Lineage_v2.2_ZH-TW.docx) |
| English | [Read online](./Data_Purity_Industrial_AI_Lineage_v2.2_EN.md) | [Download](./Data_Purity_Industrial_AI_Lineage_v2.2_EN.pdf) | [Download](./Data_Purity_Industrial_AI_Lineage_v2.2_EN.docx) |

## Core Contribution / 核心貢獻

1. Defines the progression from **value** to **data** to **evidence**.  
   建立「數值→資料→證據」的遞進關係。
2. Defines **UID (Unit ID)** and **CID (Channel ID)** as the joint identity of an industrial data channel within a plant.  
   定義UID（設備識別碼）與CID（通道識別碼）共同構成廠區內可驗證的資料身分。
3. Replaces a misleading single purity percentage with a six-dimensional **data-purity profile**.  
   以六維「資料純度剖面」取代容易掩蓋結構性缺失的單一百分比。
4. Introduces five non-compensable veto conditions for critical AI use.  
   提出五項不可由平均分數抵銷的AI證據資格否決條件。
5. Proposes the P0-P4 industrial data-lineage classification and corresponding AI-use boundaries.  
   提出P0-P4工業資料血統分類及相應的AI使用邊界。
6. Separates protocol capability from implementation evidence: Modbus, MQTT, OPC UA, EtherCAT, CANopen, DAQ, and native buses are assessed by implemented lineage, not by name.  
   區分協議能力與實作結果：各種協議及採集方式必須按具體血統審查，而不是按名稱決定可信度。

## Minimum Evidence Identity / 最小證據身分

```text
{UID, CID, Timestamp, Time Semantics, Value, Acquisition State, Source Type, Configuration Version}
```

- **UID (Unit ID):** the equipment identifier unique within a plant.  
  **UID（設備識別碼）：**廠區內唯一的設備身分。
- **CID (Channel ID):** the stable number of a specific data channel under one UID.  
  **CID（通道識別碼）：**同一UID之下特定資料通道的穩定編號。
- **UID + CID:** the verifiable identity of a physical data channel within the plant.  
  **UID＋CID：**共同構成廠區內可驗證的物理資料通道身分。

UID, CID, data purity, and the P0-P4 lineage classification are author-defined concepts in this publication. They are not represented as existing international standards.

UID、CID、資料純度及P0-P4血統分類為本文提出的概念，不宣稱為既有國際標準。

## Citation / 引用格式

### English

```text
CHUEH, P. (2026). Data Purity: Industrial AI Must Take Data Lineage Seriously:
Why Data from Different Sources Must Not Be Fed to AI as Equivalent Evidence
(Version 2.2). Embodied Worker Co., Ltd.
https://github.com/pohsuntw-lab/asns-public-definition/tree/main/data-purity
```

### 繁體中文

```text
闕伯勳（2026）。《資料純度：工業人工智慧必須正視資料血統——
為什麼不是任何來源的資料都能被當作同等證據餵給AI》（版本2.2）。
具象職人股份有限公司。
https://github.com/pohsuntw-lab/asns-public-definition/tree/main/data-purity
```

Machine-readable metadata is provided in [`CITATION.cff`](./CITATION.cff). File hashes are provided in [`SHA256SUMS`](./SHA256SUMS).

## Public Disclosure Boundary / 公開邊界

This publication defines concepts, evaluation dimensions, evidentiary boundaries, and research directions. It does not disclose internal communication frames, firmware, source code, algorithms, security configurations, customer data, or undisclosed ASNS implementation details.

本文公開概念、評估維度、證據邊界與研究方向，不公開內部通訊訊框、韌體、原始碼、演算法、資安配置、客戶資料及未公開的ASNS實作細節。

© 2026 Embodied Worker Co., Ltd.（具象職人股份有限公司）. All rights reserved.
