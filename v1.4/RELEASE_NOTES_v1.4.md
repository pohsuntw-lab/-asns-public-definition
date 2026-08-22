# ASNS Public Definition White Paper v1.4

**Release date:** August 23, 2026  
**發布日期：**2026年8月23日

## English

Version 1.4 formalizes the two-level evidence identity model used throughout the ASNS public definition:

- **UID (Unit ID):** the plant-unique and stable identity of an equipment unit.
- **CID (Channel ID):** the stable identity of a specific physical data channel under one UID.
- **UID + CID:** the verifiable identity of a physical data channel across time, names, versions, and systems.

This release updates the minimum L1 record, evidence retrieval semantics, AI traceability requirements, public verification conditions, component responsibilities, and terminology disclosures to use UID + CID consistently. It also clarifies that UID, CID, data purity, and the P0–P4 lineage classification are author-defined concepts rather than existing international standards.

Version 1.4 preserves the architecture, thirteen-chapter structure, engineering boundaries, public/non-public disclosure boundary, and references of Version 1.3. Version 1.3 remains available as an immutable historical release.

## 繁體中文

版本1.4正式確立ASNS公開定義所採用的兩層證據身分模型：

- **UID（Unit ID，設備識別碼）：**廠區內唯一且穩定的設備單元身分。
- **CID（Channel ID，通道識別碼）：**同一UID之下特定物理資料通道的穩定身分。
- **UID＋CID：**物理資料通道在跨時間、跨名稱、跨版本與跨系統時維持連續指認的可驗證身分。

本次更新統一調整最低L1紀錄、證據查詢語意、AI可追溯要求、公開驗證條件、組件責任與名詞聲明，使全文一致採用UID＋CID。同時明確說明：UID、CID、資料純度及P0–P4血統分類均為作者定義概念，不宣稱為既有國際標準。

版本1.4保留版本1.3的整體架構、十三章結構、工程邊界、公開與不公開揭露邊界及參考文獻。版本1.3繼續作為不可變更的歷史版本保存。

## Files / 檔案

- English: Markdown, PDF, and DOCX
- Traditional Chinese: Markdown, PDF, and DOCX
- `CITATION.cff`: citation metadata
- `SHA256SUMS`: public integrity verification

## Rights and disclaimer / 權利與聲明

ASNS, vCAN, EDC, Tagger, UID, and CID are author-defined technical terms proposed or used by Embodied Worker Co., Ltd. and Kangaroo TEC Corporation. Publication of this architectural definition does not waive intellectual-property rights or disclose non-public implementation details.

ASNS、vCAN、EDC、Tagger、UID與CID為具象職人股份有限公司及肯革陸科技提出或使用的自定義技術名稱。公開本架構定義不等於放棄智慧財產權，亦不代表揭露未公開的實作細節。
