# ASNS — AI Sensory Neural System

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21989553.svg)](https://doi.org/10.5281/zenodo.21989553)

**Evidence before inference. Replay before trust.**

ASNS is an evidence-first architecture for industrial AI. It structures channel identity, time semantics, acquisition state, source lineage, and configuration context at or before database ingestion, turning physical-world signals into traceable, replayable, and verifiable time-series evidence before the data is used by AI.

> AI needs more than data. It needs evidence.

This repository asks a foundational question: **What kind of perception and memory architecture does AI require before it can enter the physical world?**

[繁體中文](#繁體中文) · [English](#english) · [White Papers](#white-papers) · [Data Purity Paper](./data-purity/) · [Citation](#citation) · [Technical Notice](#technical-notice)

---

## Latest Release / 最新版本

### ASNS Public Definition White Paper v1.4

**Version 1.4 · Published August 23, 2026**

Version 1.4 formally defines a two-level evidence identity: **UID (Unit ID)** identifies the equipment unit, while **CID (Channel ID)** identifies a stable physical data channel under that UID. Together, **UID + CID** constitute a verifiable physical data-channel identity.

版本1.4正式定義兩層證據身分：**UID（Unit ID）**用於識別設備單元，**CID（Channel ID）**用於識別該UID之下穩定的物理資料通道；兩者共同構成可驗證的物理資料通道身分。

[Open the bilingual publication package / 開啟中英文正式發布資料](./v1.4/README.md)

---

## Status of the Terms Used in This Repository

ASNS, vCAN, EDC, Tagger, UID, and CID are author-defined technical terms used by Embodied Worker Co., Ltd. and Kangaroo TEC Corporation to describe an implemented evidence-first industrial AI architecture. They are not presented as existing international standards.

- **ASNS** is the overall sensing, evidence, and knowledge architecture.
- **vCAN** is an identity-aware sensing communication protocol and data language implemented on CAN 2.0B.
- **EDC** is the edge-side data core used to preserve and serve L1 time-series evidence.
- **Tagger** is the engineering workspace used for replay, annotation, baseline formation, and reviewed knowledge.
- **UID (Unit ID)** is the stable identifier assigned to an equipment unit within a defined deployment scope.
- **CID (Channel ID)** is the stable identifier assigned to a specific physical data channel under one UID.
- **UID + CID** jointly constitute the verifiable identity of a physical data channel within that deployment scope.

This repository publishes architectural roles, engineering boundaries, minimum evidence requirements, and verification principles. It does not publish internal frame formats, firmware, source code, algorithms, security configurations, or other proprietary implementation details.

中文說明：ASNS、vCAN、EDC、Tagger、UID與CID為具象職人股份有限公司及肯革陸科技有限公司用於描述Evidence-First工業AI架構及現行實作的自定義技術名稱，並非既有國際標準。

- **UID（Unit ID）**是設備單元在特定部署範圍內的穩定識別碼。
- **CID（Channel ID）**是同一UID之下特定物理資料通道的穩定識別碼。
- **UID＋CID**共同構成該部署範圍內可驗證的物理資料通道身分。

本儲存庫公開其架構角色、工程邊界、最低證據要求與驗證原則，不公開內部訊框格式、韌體、原始碼、演算法、資安配置及其他專有實作細節。

## Why ASNS

Industrial IoT made machines connectable. It did not automatically make their data understandable to AI. A value and timestamp alone cannot reliably establish channel identity, event-time meaning, acquisition state, preservation of the original observation, or the evidence behind a conclusion.

```mermaid
flowchart TD
    A["Physical signals"] --> B["vCAN / approved source adapter"]
    B --> C["EDC · L1 evidence memory"]
    C --> D["L2 · recalculable derivatives"]
    C --> E["Tagger · replay and annotation"]
    D --> E
    E --> F["L3 · reviewed knowledge"]
    C --> G["AI / RAG / reporting"]
    F --> G
```

## Architecture at a Glance

| Component | Public role | Explicit boundary |
|---|---|---|
| **ASNS** — AI Sensory Neural System | Overall sensing, evidence, and knowledge architecture positioned before industrial AI | Does not replace deterministic control or safety systems |
| **vCAN** — Volapük CANBUS | Identity-aware sensing and communication based on CAN 2.0B | Does not perform AI inference or equipment control |
| **EDC** — EdgeAI Data Core | Edge-side L1 evidence memory with read-only query interfaces | Is not an AI model, SCADA system, or controller |
| **Tagger** | Workspace for replay, annotation, golden baselines, and reviewed knowledge | Does not independently declare equipment failure |
| **L1** | Original acquisition records that are not overwritable through supported user interfaces | Does not claim that the sensor itself is always correct |
| **L2** | Versioned and recalculable transformations, features, and behavior models | Cannot overwrite or impersonate L1 |
| **L3** | Human-reviewed knowledge linked back to evidence | Unreviewed AI output does not automatically qualify |

The minimum public L1 record is:

```text
{UID, CID, Timestamp, Time Semantics, Value, Acquisition State, Source Type, Configuration Version}
```

## Public Verification Conditions

An ASNS-aligned deployment should be able to demonstrate:

1. Stable UID for every equipment unit within the defined deployment scope.
2. Stable CID for every physical data channel under its UID.
3. UID and CID stored or deterministically recoverable with every L1 record.
4. Explicit timestamp semantics.
5. Acquisition state stored together with the observed value.
6. Traceable source type and configuration version.
7. No supported user path capable of overwriting historical L1 evidence.
8. Recalculable and versioned L2 outputs.
9. Human-reviewed L3 knowledge linked back to identifiable evidence.
10. AI conclusions linked to UID, CID, time range, data granularity, transformation version, and knowledge source.

Using CAN, Modbus, an edge database, a time-series database, or an annotation tool does not by itself establish alignment with ASNS. Conversely, an external system may follow similar Evidence-First AI principles without claiming to be an ASNS implementation.

## Design Boundaries

ASNS does **not** replace PLCs, SCADA, SIS, or deterministic high-speed control. AI does not participate in high-speed closed-loop control.

Native vCAN evidence is classified as **L1-V**. Within the currently verified standard implementation scope, approved read-only Modbus mirror data with explicit lineage is classified as **L1-S**. This is a current implementation boundary, not a claim that Modbus is inherently evidentiary.

MQTT, OPC UA, BACnet, and arbitrary PLC points do not automatically qualify as L1 merely because they can be connected. Any source requires an explicit adapter specification, provenance boundary, time semantics, acquisition-state mapping, configuration version, and deployment verification.

---

## 繁體中文

### ASNS是什麼

**ASNS（AI Sensory Neural System，AI感知神經系統）**是部署在物理現場與AI應用之間的證據基礎設施。

它不以AI取代PLC、SCADA、SIS或高速確定性控制，也不是另一套雲端看板。ASNS的目標，是在AI進行診斷或判斷以前，先把現場資料轉化為可追溯、可回放、可驗證的時序證據。

### 五項核心原則

1. **UID識別設備單元，CID識別物理資料通道；UID＋CID共同構成可驗證的資料身分，Tag則是人類可讀的別名。**
2. **時間必須具有明確語意。**事件時間、接收時間與入庫時間不得混為一談。
3. **採集狀態必須與數值共同保存。**通訊異常不能被誤判為物理異常。
4. **L1在系統支援介面內對使用者不可覆寫。**修正與轉換應在具有版本資訊的L2產生。
5. **每一項判斷都必須能回到證據。**AI結論應指出UID、CID、時間區間、資料粒度、L2版本與知識來源。

AI可以修正判斷，但不能為了符合新的判斷而修改歷史證據。

### 公開驗證原則

符合ASNS原則的部署，至少應能公開驗證下列事項：

1. 每個設備單元具有穩定UID。
2. 每個物理資料通道在其UID之下具有穩定CID。
3. 每筆L1紀錄均攜帶或能確定性還原UID與CID。
4. 時間戳具有明確的時間語意。
5. 採集狀態與觀測數值共同保存。
6. 資料來源類型與配置版本可追溯。
7. 系統支援的使用者介面不存在覆寫歷史L1證據的路徑。
8. L2轉換結果具有版本且可重新計算。
9. L3知識經過人工審核，並能連結回原始證據。
10. AI結論能連結至UID、CID、時間區間、資料粒度、轉換版本與知識來源。

---

## English

### What ASNS Is

ASNS is physical-world evidence infrastructure positioned between industrial sites and AI applications. It preserves identity, time semantics, acquisition state, provenance, and configuration context so that AI can retrieve, align, replay, and verify evidence instead of reasoning from anonymous or context-poor numbers.

### Evidence-to-Knowledge Cycle

**Evidence → replay → annotation → reviewed knowledge → decision support → action → verification**

AI may revise its interpretation. It may not revise historical evidence to make a new interpretation appear correct.

---

## White Papers

### ASNS Public Definition White Paper

**Version 1.4 · Published August 23, 2026**

| Language | Searchable Markdown | PDF | Editable document |
|---|---|---|---|
| Traditional Chinese | [Read online](./v1.4/ASNS_Public_Definition_White_Paper_v1.4_ZH-TW.md) | [Download PDF](./v1.4/ASNS_Public_Definition_White_Paper_v1.4_ZH-TW.pdf) | [Download DOCX](./v1.4/ASNS_Public_Definition_White_Paper_v1.4_ZH-TW.docx) |
| English | [Read online](./v1.4/ASNS_Public_Definition_White_Paper_v1.4_EN.md) | [Download PDF](./v1.4/ASNS_Public_Definition_White_Paper_v1.4_EN.pdf) | [Download DOCX](./v1.4/ASNS_Public_Definition_White_Paper_v1.4_EN.docx) |

- [Publication overview / 發布說明](./v1.4/README.md)
- [Release notes / 版本說明](./v1.4/RELEASE_NOTES_v1.4.md)
- [Machine-readable citation](./v1.4/CITATION.cff)
- [SHA-256 verification](./v1.4/SHA256SUMS)

## Data Purity Research Paper / 資料純度研究論文

**Version 2.2 · Published August 23, 2026**

This bilingual research paper argues that industrial AI must evaluate data lineage, identity, time semantics, acquisition state, and replayability before treating data from different sources as equivalent evidence.

本中英文研究論文主張：工業AI在使用資料之前，必須先審視其來源血統、身分、時間語意、採集狀態與可回放性；不同來源的資料，不應被視為具有同等證據效力。

| Language | Searchable Markdown | PDF | Editable document |
|---|---|---|---|
| Traditional Chinese | [Read online](./data-purity/Data_Purity_Industrial_AI_Lineage_v2.2_ZH-TW.md) | [Download PDF](./data-purity/Data_Purity_Industrial_AI_Lineage_v2.2_ZH-TW.pdf) | [Download DOCX](./data-purity/Data_Purity_Industrial_AI_Lineage_v2.2_ZH-TW.docx) |
| English | [Read online](./data-purity/Data_Purity_Industrial_AI_Lineage_v2.2_EN.md) | [Download PDF](./data-purity/Data_Purity_Industrial_AI_Lineage_v2.2_EN.pdf) | [Download DOCX](./data-purity/Data_Purity_Industrial_AI_Lineage_v2.2_EN.docx) |

- [Publication overview, citation, and verification files](./data-purity/)

## Version 1.4 Changes

- Formally defines **UID (Unit ID)** as the stable identity of an equipment unit within a defined deployment scope.
- Formally defines **CID (Channel ID)** as the stable identity of a physical data channel under one UID.
- Establishes **UID + CID** as the minimum verifiable identity of a physical data channel.
- Distinguishes stable machine-readable identity from human-readable Tag names.
- Adds UID and CID requirements to the minimum public L1 record.
- Expands the public verification conditions for equipment identity, channel identity, timestamp semantics, acquisition state, source lineage, configuration version, L1 immutability, L2 reproducibility, L3 review, and AI evidence linkage.
- Clarifies that UID, CID, ASNS, vCAN, EDC, and Tagger are author-defined technical terms rather than existing international standards.
- Preserves the public disclosure boundary without exposing internal frame formats, firmware, algorithms, source code, security configurations, customer data, or proprietary implementation details.

## Citation

```text
CHUEH, P. (2026). Before AI Enters the Physical World: How ASNS Turns
Industrial Data into Replayable Time-Series Evidence (Version 1.4).
Embodied Worker Co., Ltd. https://doi.org/10.5281/zenodo.22064492

- **Permanent DOI for all versions:** [10.5281/zenodo.21989553](https://doi.org/10.5281/zenodo.21989553)
- **Version 1.4 DOI:** [10.5281/zenodo.22064492](https://doi.org/10.5281/zenodo.22064492)
```

- **Permanent DOI for all versions:** [10.5281/zenodo.21989553](https://doi.org/10.5281/zenodo.21989553)
- A version-specific DOI may be added after the Version 1.4 Zenodo record is published.

Machine-readable citation metadata is provided in [`v1.4/CITATION.cff`](./v1.4/CITATION.cff).

## Keywords

Industrial AI, Evidence-First AI, Data Purity, Data Lineage, Provenance, UID, Unit Identity, CID, Channel Identity, UID + CID, Physical Data-Channel Identity, Event Time, Acquisition State, Time Semantics, Source Lineage, Time-Series Evidence, L1, L2, L3, Historical Replay, Auditable Knowledge, Golden Baseline, Deviation Management, Public Verification Conditions.

## Author and Publisher

- **Author:** CHUEH POHSUN（闕伯勲）
- **Publisher:** Embodied Worker Co., Ltd.（具象職人股份有限公司）
- **Technical architecture:** Kangaroo TEC Corporation（肯革陸科技有限公司）

## Technical Notice

ASNS, vCAN, EDC, Tagger, UID, and CID are author-defined technical terms and are not presented as existing international standards. This repository publicly describes their architectural principles, public contracts, and verification boundaries.

It does not constitute a complete communication protocol, product specification, performance warranty, safety-control design, or authorization to reproduce an implementation. Actual functions and sampling capabilities are governed by official product specifications, deployment design, and verification results.

Internal frame formats, algorithms, firmware, source code, security configurations, customer data, and undisclosed implementation details are outside the scope of this publication.

本文使用的ASNS、vCAN、EDC、Tagger、UID與CID為自定義技術名稱，並非既有國際標準。本儲存庫公開說明其架構原則、公開契約與驗證邊界，不構成完整通信協定、產品規格、性能保證、安全控制設計或實作授權。

實際功能與採樣能力應以正式產品規格、部署設計與驗證結果為準。內部訊框格式、演算法、韌體、原始碼、資安配置、客戶資料與其他未公開實作細節不在本次公開範圍內。

See [`COPYRIGHT.md`](./COPYRIGHT.md) for the rights statement.

© 2026 Embodied Worker Co., Ltd. All rights reserved.
