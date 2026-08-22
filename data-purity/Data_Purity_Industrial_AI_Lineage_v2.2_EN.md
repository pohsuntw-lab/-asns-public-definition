# Data Purity: Industrial AI Must Take Data Lineage Seriously

## Why Data from Different Sources Must Not Be Fed to AI as Equivalent Evidence

**Research Paper**  
**Author:** Pohsun Chueh  
**Affiliation:** Embodied Worker Co., Ltd.  
**Version:** 2.2 | August 2026

> This paper represents the author's views only and does not represent the position of the affiliated institution.

## Abstract

Industrial artificial intelligence has long operated under a foundational misconception: if data can be read through an interface, stored in a database, and plotted as a curve, it is considered suitable for AI. This assumption overlooks the most consequential property of industrial data: its lineage. Industrial data is not a set of numbers that exists independently of the physical site. It is jointly produced by specific sensors, controllers, acquisition programs, communication paths, point mappings, clock systems, transformation logic, and configuration versions. Two identical values do not have the same evidentiary force if one carries source-side sensor event time while the other is obtained through PLC polling, a SCADA mirror, or a messaging-platform relay. Yet many industrial AI projects flatten these different origins into the same time-series table before model training, thereby producing training data that is format-consistent but lineage-unknown.

This paper introduces **data purity** as the degree to which data lineage, identity, event time, acquisition state, configuration conditions, transformation history, and replayable context are preserved from the occurrence of a physical event to consumption by AI. Data purity is neither conventional post hoc data cleaning nor an absolute ranking of communication protocols. It requires industry and academia to examine data origin rigorously: the ability of a protocol to transmit a value does not mean that the context required for the value to serve as evidence is automatically preserved; likewise, model readability does not grant data evidentiary eligibility for training, diagnosis, or critical decision-making.

Building on the proposition that **value is not data and data is not evidence**, this paper develops a five-level classification of industrial data lineage and a purity profile composed of source identity, time semantics, acquisition state, transformation transparency, configuration traceability, and replayability. Low-lineage data is not necessarily useless, but its permitted uses must be constrained. Data of different lineages must not be mixed for training without stratification, identification, and calibration. AI outputs should also disclose the lineage level of the evidence on which they rely. The AI Sensory Neural System (ASNS) is presented only as an implementation example of source-side binding and evidence preservation, not as the main subject of the argument. The paper ultimately calls for data birth certificates, lineage classification, evidentiary eligibility reviews, and cross-lineage controlled experiments so that the question "what data may be used for what AI task" becomes empirically testable.

**Keywords:** data purity; data lineage; data provenance; industrial artificial intelligence; event time; source traceability; evidentiary eligibility; ASNS

> **Position of this paper.** Industrial AI does not primarily lack more values. It lacks data that can explain where it came from. Data of different lineages may be used, but source differences must not be erased before AI consumption, and such data must not be mixed as equivalent evidence for training, validation, or decision-making.

# 1. Framing the Problem: Does Industry Possess Data, or Values Without a History?

## 1.1 The Industrial AI Bottleneck Is Moving from Algorithms to Data Foundations

Over the past decade, artificial intelligence algorithms, computing power, and development tools have advanced rapidly, yet the large-scale deployment of industrial AI remains far below public expectations. The meta-review by Li, Cheng, Møller, and Lee in *Computers in Industry* identified 82 data issues in industrial AI and classified them across seven stages of the data life cycle, explicitly calling for a transition from model-centric to data-centric AI [1]. Aras surveyed 835 industrial executives in the United States, Europe, and Japan and found that nearly 80% of firms still lacked sufficient capacity to use AI effectively [2]. In KPMG's third-quarter 2025 survey, the proportion of respondents identifying data quality as a major barrier increased from 56% in the preceding quarter to 82% [3][4]. These studies use different methods and must not be combined into a single failure-rate statistic. Nevertheless, they converge on the same point: industrial AI does not lack models; it lacks a data foundation that can be understood, verified, and held accountable.

Current discussion generally attributes the problem to missing values, outliers, incorrect labels, class imbalance, or data drift. These issues matter, but most occur after data has already entered a dataset. A more fundamental problem arises earlier: when data crosses from the physical world into a digital system, does it retain its identity, event time, acquisition state, and source path? If that information is lost at the source, sophisticated downstream cleaning may improve statistical appearance, but it cannot recreate physical context that no longer exists.

## 1.2 Interface-Readable Is Mistaken for AI-Usable

Industrial digitalization projects frequently claim readiness for AI because "the equipment is connected," "the data is in SCADA," "the values can be read through OPC UA or MQTT," or "the historian contains years of records." Such statements confuse connectivity and visibility with evidentiary eligibility. An interface returning a value proves only that a system emitted that value at a certain time. It does not automatically prove which physical event the value represents, when the event occurred, how many scans or relays it traversed, whether it was resampled, whether it is a substituted value, or which measurement range and configuration were active.

If industrial AI continues to accept this ambiguous premise, models will unknowingly learn patterns created by communication delays, polling schedules, point-maintenance errors, configuration changes, and manual value substitution. A model may perform well on experimental data yet fail rapidly after a sensor, gateway, sampling period, or shift arrangement changes. The problem is not that AI lacks intelligence. The problem is that its input data never disclosed its own history.

## 1.3 Core Research Questions

This paper does not attempt to prove that one communication protocol is inherently clean, nor does it argue that data from other protocols must never be used by AI. It asks four questions that industry and academia must answer directly:

1. Under what conditions does an industrial value acquire a verifiable data identity?
2. May data produced through different acquisition paths be treated as equivalent training samples without declaring their sources?
3. How much lineage is lost during transmission, mapping, aggregation, and export, and how should that loss be measured?
4. What lineage level is required to support trend analysis, fault diagnosis, causal judgment, and critical decision-making?

The paper uses conceptual construction, standards comparison, and architectural analysis to propose a data-purity framework that can be tested by subsequent experiments. It does not claim to present a completed international standard. Its purpose is to compel researchers to stop treating all industrial data as undifferentiated numbers and to establish reproducible methods for evaluating origin, time, transformation, and responsibility.

# 2. Value Is Not Data, and Data Is Not Evidence

## 2.1 Three Levels, Not Three Names

The most common error in industrial practice is to equate "a value was collected" with "we possess data," and then to equate "we possess data" with "we possess evidence suitable for AI." This paper distinguishes three progressive levels of industrial information objects.

**Table 1. Progressive relationship among value, data, and evidence**

| Level | Definition | Required components | Question it can answer |
|---|---|---|---|
| Value | An isolated physical reading or register result | Number only | "How much was read?" |
| Data | A value with basic context | Value + identity + unit + time | "Who read how much, and when?" |
| Evidence | Verifiable, traceable, and replayable data | Data + source lineage + acquisition state + configuration version + transformation record + context | "Where did this value come from, what happened to it, why is it trustworthy, and can it be reviewed?" |

"75.3" is merely a value. It becomes data only when the system can establish that it represents `Reactor_Temperature_01`, in degrees Celsius, at a defined event time. It acquires evidentiary properties only when the sensor identity, acquisition path, quality state, range configuration, and transformation process can be traced and the surrounding event window can be replayed. Industrial AI does not learn abstract numbers; it attempts to learn facts about the physical world under specified conditions. When identity and origin are severed, the model can learn only statistical associations without a chain of responsibility.

## 2.2 Identical Values Can Have Different Evidentiary Force

Suppose the speed of a motor is reported as 1,450 rpm. One value is captured directly with an event timestamp generated at the sensor. A second is read from a PLC register by a gateway that polls once per second. A third is exported from a SCADA historian after one-minute averaging. A fourth arrives in an MQTT message containing only a tag and value. A fifth is manually entered by an operator in a report. The numerical values may be identical, but they are not the same kind of evidence.

The source-side value may support analysis of event order and transient behavior. The polled value must be interpreted in light of the PLC scan and polling delay. The one-minute average has lost peaks and the order of changes. A message without event time establishes when the message arrived, not when the physical event occurred. A manually entered value additionally requires the operator, basis, and modification time to be recorded. If these five classes are placed in one training table and reduced to `timestamp`, `tag`, and `value`, their format becomes uniform while their evidentiary differences disappear.

> **Key judgment.** A uniform table schema does not establish uniform lineage. Identical values do not have identical evidentiary force. The most dangerous standardization in AI training is the standardization that erases source differences.

## 2.3 Industrial Datasets Are Undergoing a Dangerous Flattening

For convenient storage, modeling, and visualization, industrial data is commonly transformed into a standard time-series table. This normalization is often necessary. The problem is that systems frequently standardize fields without preserving lineage. Sensor source time, PLC scan time, gateway receipt time, and database write time are collapsed into one `timestamp` field. Physical measuring points, register addresses, SCADA tags, and business names are collapsed into one `tag` field. True measurements, cached values, interpolated values, and defaults are collapsed into one `value` field.

This is not ordinary data cleaning; it is evidence degradation. Distinguishable records are compressed into a surface form in which they can no longer be distinguished. The model cannot know which samples are direct measurements, system mirrors, aggregated values, or stale values maintained during a communication outage. The resulting dataset is not clean. It is orderly in appearance and lineage-deficient in substance.

# 3. What Industrial Data Lineage Means

## 3.1 Lineage Is Not a Source Note; It Is a Chain of Responsibility

The term **industrial data lineage** corresponds academically to data lineage and data provenance, but its industrial meaning emphasizes a continuous chain of responsibility from the physical world to the digital system. Complete lineage must answer at least six questions.

**Table 2. Six fundamental questions of industrial data lineage**

| Question | Required record | Consequence of absence |
|---|---|---|
| Who produced it? | Stable identity of the sensor, equipment, controller, person, or external system | The measured object and responsible source cannot be confirmed |
| When did it occur? | Event time, sampling time, receipt time, and the semantics of each | Event order and causal windows cannot be aligned |
| How was it acquired? | Acquisition method, protocol, scan or polling cycle, and clock source | Delay, jitter, and omission cannot be estimated |
| What did it pass through? | Mapping, forwarding, aggregation, interpolation, filtering, unit conversion, and resampling | It is unclear whether the value still represents the original event |
| What was the configuration? | Range, calibration, firmware, point table, algorithm, and configuration version | Long-term drift and version differences cannot be explained |
| Can it be reviewed? | Raw event window, associated states, operator records, and derivation lineage | AI conclusions cannot be replayed, audited, or assigned responsibility |

If a system can answer only that "the data came from a database," it has identified the data's current location, not its lineage. A database is where data resides now, not where it was born. Genuine lineage must cross sensors, controllers, communications, gateways, platforms, and applications down to the exact field consumed by the model.

## 3.2 Identity Lineage: A Tag Is a Name, Not a Durable Identity

Industrial tags commonly depend on PLC point lists, SCADA configurations, and Excel files. After equipment is renamed, a measuring point is replaced, a range is adjusted, or a production line is modified, an unsynchronized external point list can cause historical and current data to share one name while representing different objects, or to use different names for the same object. AI cannot infer these changes automatically; it interprets them as behavioral drift.

AI therefore requires an identity that is more than a readable string. The identity must remain associated with the equipment, channel, physical quantity, unit, installation position, and validity interval. This paper defines **UID (Unit ID)** as an equipment identifier that is unique within a plant, and **CID (Channel ID)** as the stable number of a specific data channel inside that equipment. A CID needs to be unique only within the namespace of a single UID. For example, it may identify voltage channel 37 in one power meter. **UID + CID jointly constitute a verifiable data identity within the plant and form the smallest atomic unit of identity lineage.** CID in this paper is an author-defined industrial data-channel identity concept and is not asserted to be an existing standard bearing the same abbreviation.

The effective and expiry times of an identity, and the configuration version that defines it, are themselves part of lineage. Without identity lineage, a supposedly long historical record may simply concatenate measurements made under different physical conditions.

## 3.3 Time Lineage: A Timestamp Must State Who Created It, Where, and Why

Industrial systems may contain event occurrence time, device sampling time, PLC scan time, gateway receipt time, server processing time, and database write time. All can be formatted as millisecond-resolution ISO timestamps, but they do not represent the same physical meaning. Precision cannot be inferred from decimal places alone. Software time displayed to microseconds but derived from an unsynchronized clock may be less trustworthy than well-synchronized source time recorded to milliseconds.

Time lineage should record where a timestamp was generated, its clock source, synchronization method, estimated error, and time semantics. If no source-side event time exists, the system must state honestly that it uses receipt time or polling time rather than presenting that timestamp as the time of the physical event. Only then can researchers determine whether signals may be causally aligned, whether millisecond order can be studied, and whether the model is merely learning network and polling mechanisms.

## 3.4 Transformation Lineage: Every Convenience Can Remove Evidence

Between the site and the AI system, industrial data often undergoes register mapping, unit conversion, filtering, aggregation, resampling, missing-value imputation, outlier removal, feature extraction, and report export. Each operation may be justified, but it must leave a transformation record. A one-minute average is not the original one-second series. RMS is not an instantaneous waveform. A feature vector is not the original event. A SCADA trend is not the controller's actual scan sequence.

Data governance often describes these outputs as cleaned, high-quality data while failing to preserve their original inputs, parameters, and algorithm versions. The model receives a tidier dataset but loses the ability to test whether a transformation changed a fault signature. The basic rule of transformation lineage is that every derived value must disclose which inputs, time window, algorithm version, and parameters produced it. Otherwise, it is unauditable secondary data.

# 4. Data Purity: Measuring How Much Lineage Has Been Preserved

## 4.1 A Revised Definition of Data Purity

This paper defines **data purity** as the degree to which source identity, time semantics, acquisition state, configuration conditions, transformation history, and replayable context are completely preserved and verifiable throughout the path from a physical event to AI consumption. Purity is not moral cleanliness, nor is it simply numerical accuracy. It measures how much lineage remains when data is treated as evidence of the physical world, what has been altered, and how much can still be independently reviewed.

Data purity complements conventional data-quality dimensions. Accuracy, completeness, consistency, and timeliness ask whether a dataset is usable. Data purity first asks what the data actually is. A record can be statistically complete and format-consistent yet lack evidentiary eligibility because its origin is unknown. Conversely, a record can have clear lineage while remaining inaccurate because of sensor drift. Data purity does not replace metrological calibration or data quality; it supplies the lineage dimension that both have often omitted.

## 4.2 A Single Percentage Must Not Conceal Structural Absence

An earlier version of this framework attempted to calculate one purity percentage from temporal determinism, timestamp precision, semantic richness, and transmission integrity. Although convenient for comparison, that method introduced two problems. First, the weights had not been empirically calibrated across use cases. Second, a weighted average could allow a strong dimension to conceal a fatal absence in another. A semantically rich system without reliable event time remains unsuitable for millisecond causal analysis. Precisely timed data with conflicting identity remains unfit as a trustworthy training sample.

This paper therefore replaces the purity score with a **purity profile**. Every data chain is assessed separately for source identity, time lineage, state lineage, transformation transparency, configuration traceability, and replayability. Critical tasks then apply veto conditions that cannot be averaged away.

**Table 3. Core dimensions of a data-purity profile**

| Dimension | Evaluation question | Minimum evidentiary requirement |
|---|---|---|
| Source identity | Can the record be traced to a specific device, data channel, and physical quantity? | Stable UID + CID; channel-to-quantity mapping; validity interval |
| Time lineage | Who produced the time, and does it mean event, sampling, receipt, or write time? | Time semantics; clock source; error statement |
| Acquisition state | Can true, stale, substitute, missing, and communication-fault values be distinguished? | Quality code; acquisition state; reason for abnormality |
| Transformation transparency | Are mapping, aggregation, resampling, imputation, and algorithms recorded? | Input lineage; parameters; algorithm version |
| Configuration traceability | Are the active range, calibration, point list, and firmware known? | Configuration version; effective interval; change record |
| Replayability | Can the event window be restored and derived results recalculated? | Original window or verifiable evidence; associated context |

## 4.3 Five Veto Conditions Before Data Enters AI

The following conditions do not mean that data has no possible use. They mean that, if any condition is met, the data must not enter a critical industrial AI task without remediation and explicit use restrictions.

1. **Unknown source.** Data that cannot be traced to equipment, a measuring point, a system, or an accountable person must not serve as critical diagnostic evidence.
2. **Unknown event time.** Data containing only server receipt time or database write time must not support causal analysis that requires strict event order.
3. **Unknown transformation.** Data of unknown aggregation, filtering, imputation, resampling, or manual modification history must not be mixed as equivalent to original acquisition data.
4. **Unknown configuration version.** Data spanning equipment replacement, range adjustment, or firmware upgrade must not be merged directly into a long-term baseline without segmentation.
5. **No replay path.** Data that cannot return to the original window, associated states, and algorithm version must not independently support high-risk automated decisions.

## 4.4 A Five-Level Classification of Industrial Data Lineage

To make the framework operational, this paper proposes five lineage levels. The level applies to a specific implemented data chain, not to a protocol name. Implementations using the same protocol may belong to different levels.

**Table 4. Five levels of industrial data lineage and AI-use boundaries**

| Level | Lineage characteristics | Typical source form | Principle for AI use |
|---|---|---|---|
| P0 Source-native evidence | Source identity, event time, state, and configuration are complete; direct replay is possible | Source-side sensor, native bus, synchronized acquisition | May support high-confidence diagnosis, baselines, and critical decision support; control still requires independent verification |
| P1 Traceable mapping | Data passes through a PLC, controller, or gateway, but path, period, and transformation are known | Register mapping, controller variable, traceable gateway | May support diagnosis and prediction after delay and mapping uncertainty are modeled |
| P2 System mirror | Data is copied from SCADA, a historian, MES, or another platform; source relationships are partially retained | System export, mirrored database, platform API | Suitable mainly for trend, operational, and medium-risk analysis; source comparison is required |
| P3 Message relay | A message or API contains a value but lacks source event time, acquisition state, or transformation history | Minimal MQTT payload, API relay, generic JSON | Suitable for notifications, integration, and exploratory analysis; must not masquerade as source evidence |
| P4 Unverifiable secondary data | Source and transformation are unclear, or the record is manually compiled and cannot be replayed | Spreadsheet, manually entered report, unidentified data export | Reference only; not independent evidence for critical decisions |

The classification does not reject lower-level data. It prevents data identity from being misrepresented. P2 and P3 data may retain major business value, but the model must know their limitations. The most dangerous data is not low-lineage data; it is low-lineage data packaged as high-lineage evidence.

# 5. Why Data from All Protocol Sources Must Not Be Fed to AI as Equivalent

## 5.1 Protocols Solve Transmission Problems, Not Evidence Problems Automatically

A communication protocol first defines how devices or systems exchange information. It may provide determinism, a semantic model, quality codes, synchronization, or reliable transport. Whether those capabilities are implemented and preserved across layers is a separate question. Industry commonly makes one of two errors: it sees that a protocol supports a capability and assumes that the final data consumed by AI necessarily retains it, or it sees data converted into a uniform JSON structure and assumes that source differences have disappeared.

Protocol capability is therefore only one condition in the lineage chain. Data purity must be assessed through the concrete implementation: where time was created, how identity was mapped, whether state was preserved, what transformations occurred, and whether the original context remains replayable.

## 5.2 Modbus: Reading a Register Is Not the Same as Reading an Event

Modbus TCP and RTU are widely used in industry because they are simple, stable, and broadly compatible. Standard registers, however, do not normally contain the complete semantics of a physical measuring point, source event time, and configuration version. Tags depend on point tables, and time is frequently added by the polling client or gateway. The PLC scan, polling period, serial queue, and network delay can jointly determine when a value is observed.

Modbus data can be used by AI, but the system must preserve the register address, device address, point-table version, polling period, read state, unit conversion, and time semantics. If a register value is reduced to `tag + timestamp + value`, it generally represents a traceable mapping or system mirror, not source-native evidence. Mixing it as equivalent to synchronized source-side acquisition means presenting "the time at which a value was queried" as "the time at which the event occurred."

## 5.3 MQTT: Message Arrival Is Not Physical Event Occurrence

MQTT is a publish-subscribe messaging protocol suited to system decoupling and transport across networks. It does not prohibit a payload from carrying UID, CID, source time, quality state, configuration version, and transformation records. MQTT is therefore not inherently low-purity [16]. The practical problem is that many implementations transmit only a topic, time, and value, or assign a new timestamp when the platform receives the message. The system then knows when the message reached a broker or consumer but not when the physical event occurred.

"Can MQTT data be fed to AI?" is therefore the wrong question. The correct question is whether the message payload preserves source lineage. If it does, MQTT can be a reliable transport path. If it does not, the record must be treated as a relayed statement rather than as equivalent to source-native evidence.

## 5.4 OPC UA: Semantic Richness Does Not Guarantee Complete Origin

OPC UA provides a rich information model. A `DataValue` can contain `SourceTimestamp`, `ServerTimestamp`, and status information, and the specification requires `SourceTimestamp` to be preserved in specified cross-server circumstances [15]. It is therefore inaccurate to characterize OPC UA categorically as second-hand data. The protocol is capable of carrying comparatively complete lineage.

Capability, however, is not outcome. If an OPC UA server polls PLC registers, its `SourceTimestamp` may be only the best source time available to that server. If a downstream export retains only `ServerTimestamp` and value, the richer semantics are lost. If the information model is not bound to device serial numbers, point-table versions, and transformation relationships, the evidence chain remains incomplete. OPC UA data must therefore be audited by implementation rather than granted AI-ready status by protocol name.

## 5.5 EtherCAT, CANopen, and Native Acquisition: Closer to the Source but Still in Need of a Birth Certificate

EtherCAT distributed clocks can provide synchronization deviation below 1 microsecond [13]. The CANopen TIME object can distribute global network time [14]. Native buses and data-acquisition systems may also collect information closer to the physical source. These technologies are generally better positioned to preserve event sequence and transient behavior and can therefore facilitate high-lineage data.

Proximity to the source does not grant automatic eligibility. If the acquisition system lacks a stable channel identity, quality state, and configuration-change history, or if the upper layer stores only downsampled averages, the resulting record may still lose evidentiary capability. A deterministic protocol provides a better starting point; it does not replace a complete data birth certificate.

## 5.6 Conclusion of This Section: Protocols Are Not Excluded, but Evidence Must Not Be Impersonated

This paper does not prescribe that only data from one protocol may be fed to AI. It opposes a common practice: treating source-native acquisition, controller mappings, system mirrors, and message relays as equivalent after all values have been converted into one format. Protocols may differ, but data lineage must be declared. Sources may be diverse, but evidence levels must not be erased.

# 6. How Erasing Lineage Misleads Industrial AI

## 6.1 Creating False Causal Order

When signals mix event time, polling time, and receipt time, a model may place a cause after its effect or treat events hundreds of milliseconds apart as simultaneous. Fault diagnosis, process-control analysis, and multi-equipment coordination are especially dependent on event order. Without time lineage, the model receives not physical causality but an artifact produced by multiple clocks and acquisition mechanisms.

## 6.2 Learning Communication Behavior as Equipment Behavior

Polling cycles, cache refreshes, network congestion, message batches, and database-write strategies all produce stable patterns. If lineage is removed, AI may learn those system behaviors as equipment characteristics. A model may, for example, identify a fault from the fixed delay of one gateway and then fail immediately when the gateway or sampling period changes. Apparent laboratory accuracy may actually arise from a non-transferable acquisition bias.

## 6.3 Misclassifying Configuration Change as Equipment Degradation

Sensor replacement, range adjustment, calibration updates, PLC program changes, and filter-parameter changes alter data distributions. Without configuration lineage, a model cannot distinguish "the equipment has degraded" from "the measurement method has changed." Long-term predictive maintenance is especially vulnerable because years of historical data commonly span multiple equipment and configuration changes.

## 6.4 Contaminating Labels and Golden Baselines

Industrial AI often depends on a small number of failure events to establish labels or golden baselines. If an event window combines records of different lineages, alignment errors and aggregation loss can label normal segments as abnormal, average away fault signatures, or attach a human annotation to the wrong interval. In controlled experiments involving two benchmark datasets and three deep-learning architectures, Rezaei and Mirtalebi found that data corruption reduced the LSTM F1 score by 56%. In five of six experimental conditions, cleaned data produced higher diagnostic accuracy than the original pristine baseline. In the CWRU dataset, outer-race faults that all models had initially failed to detect became detectable after cleaning restored periodic fault signatures [7]. Their study tests corruption and cleaning rather than the lineage classification proposed here. It nevertheless demonstrates that the structural state of training data can determine whether a model sees a fault at all.

## 6.5 Making AI Neither Explainable nor Accountable

When a model declares an anomaly, a trend plot is insufficient if the system cannot disclose data origin, acquisition state, point-table version, and transformation algorithm. It cannot answer the question, "On what evidence did the AI base this judgment?" This is not only an explainability problem; it is an engineering-responsibility problem. Without lineage, an error cannot be localized to the sensor, communication path, mapping, data processing, or model.

# 7. Industrial Data Must Obtain Evidentiary Eligibility Before Entering AI

## 7.1 Every Class of Training Data Needs a Birth Certificate

At the initiation of an industrial AI project, an enterprise should not merely inventory available points. It should issue a birth certificate for every class of data. At minimum, the certificate should contain equipment UID, channel CID, physical object and quantity, unit, event-time semantics, clock source, acquisition path, protocol and read period, quality state, configuration version, transformation record, responsible party, and replay location.

This birth certificate is not additional paperwork. It is part of the model-training contract. Only after data scientists understand how samples are produced can they determine whether to align or downsample them, whether to stratify them, which fields may be combined, and which can serve only as reference.

## 7.2 Data of Different Lineages Must Be Stored and Trained in Separate Strata

Data from source-side acquisition, PLC mappings, SCADA mirrors, and manually completed reports must not lose source type at ingestion. Model training should retain lineage fields and conduct at least three controls: stratified sampling by lineage, comparison of single-lineage and mixed-lineage model performance, and testing for model dependence on a particular acquisition path.

When data of different lineages must be mixed, the difference must be modeled explicitly. Source type, sampling mechanism, time uncertainty, and quality state may be included as features, or cross-source calibration may be completed first. The ability to convert all records to Parquet, CSV, or tensors does not mean that they came from one physical observation process.

## 7.3 AI Outputs Must Declare Their Evidence Level

An industrial AI report should not state only that an "anomaly probability is 87%." It should also state the lineage levels used, whether critical data was missing, whether time was reliable, whether the evidence passed through mirroring or aggregation, and whether it can be replayed. Low-lineage data may generate an alert, but it must not masquerade as a definitive diagnosis. A high-risk recommendation must include a traceable evidence window.

## 7.4 Low-Lineage Data Is Not Waste, but Its Use Must Be Limited

P2, P3, and even some P4 data may remain useful for management reporting, business trends, exploratory analysis, and requirements discovery. This paper opposes indiscriminate use, not use itself. Minute-level trend data may assist energy management but cannot explain a millisecond equipment fault. A manually completed report may support business analysis but cannot substitute for sensor evidence. Use and evidentiary eligibility must be commensurate.

# 8. ASNS as an Implementation Example of Source-Side Lineage Preservation

## 8.1 ASNS Is Not the Main Subject but an Engineering Response to the Proposition

The value of the **AI Sensory Neural System (ASNS)** does not lie in claiming superiority over all communication protocols. It lies in attempting to preserve a data birth certificate at the earliest controllable point of production. ASNS treats data as an evidence object rather than merely as a transmittable value. It does not replace PLC, SCADA, SIS, MES, or historians and does not perform high-speed closed-loop control. It creates a read-only, traceable, replayable evidence path alongside deterministic control systems.

## 8.2 Minimum Evidence Record

The minimum ASNS L1 record can be represented as:

```text
{UID, CID, Timestamp, Time Semantics, Value, Acquisition State, Source Type, Configuration Version}
```

The importance of this record lies not in its syntax but in the inseparability of its fields. UID identifies a specific device within the plant. CID identifies a specific data channel under that UID. Both must be preserved; losing either can cause identity collision or channel misidentification. A value must not be separated from identity. Time must not be separated from semantics. Acquisition state must not disappear during export. Source type and configuration version must not exist only in an external document.

ASNS may admit data from Modbus mirrors, data-acquisition systems, EtherCAT, or other high-speed sources into the evidence layer. Such data must retain source type, transformation path, and purity conditions. Different origins must not be presented as identical lineage.

## 8.3 Replayability Is the Final Test of Lineage

A lineage record that cannot support event replay may remain little more than metadata. ASNS requires the system to restore an event window under explicit time semantics, associate equipment states, other sensors, operator actions, and configuration versions, and trace the algorithms used to produce derived features and reports.

High-speed raw data does not necessarily need to be stored in full forever. A system may use short-term buffering, event-triggered retention, and long-term structured evidence tiers. Every critical judgment, however, should be able to return to sufficiently complete physical context.

# 9. Data Purity Requires Academic Rigor

## 9.1 Existing Datasets Need Lineage Annotation

Many industrial AI papers describe model architecture, learning rate, and training epochs in detail while omitting who acquired the data, where timestamps were generated, whether the signals passed through PLC and SCADA, whether resampling occurred, and whether the point table changed. Future industrial AI datasets should treat lineage as a basic experimental condition rather than as supplementary documentation. Accuracy reported without lineage is insufficient to show that a model has learned the physical process.

## 9.2 Cross-Lineage Controlled Experiments Are Necessary

Data purity becomes a scientific concept through experiments, not through additional slogans. Under the same physical events, model, and task, researchers should compare source-side acquisition, controller mappings, system mirrors, and message-relay data. They should remove source time, quality state, configuration version, and transformation records one at a time and measure changes in accuracy, false-alarm rate, calibration error, transferability, and explanation stability.

In the electroslag-remelting vacuum-pumping process of a steel manufacturer, Bayram, Ahmed, and Hallin reported that an end-to-end, data-quality-driven framework produced an approximately 12% improvement in model performance and a fourfold reduction in prediction latency in that specific case [6]. This result does not prove the lineage classification developed here, but it shows that improving the data foundation can produce gains comparable to, or greater than, replacing algorithms. Future work should decompose data quality further and measure the specific contribution of lineage completeness.

## 9.3 Task-Specific Evidentiary Eligibility Standards Are Required

Different tasks require different evidence. Monthly energy trends do not require microsecond source time, whereas bearing-impact diagnosis may require synchronized high-frequency acquisition. Business forecasting can use mirrors of business systems; safety interlocks must remain under deterministic control rather than being replaced by AI. Academia should not seek one purity threshold for all tasks. It should establish a relationship among task risk, time scale, and lineage requirements.

## 9.4 The Relationship Between Lineage and Model Trustworthiness Must Be Quantified

Future studies should ask at least the following questions. Does missing lineage degrade model calibration? Does mixed-source data create invisible leakage? Can configuration lineage improve cross-year transferability? Does replayability improve root-cause explanation and responsibility assignment? Should high-lineage data carry greater value in industrial data exchange? Data purity can develop from an industrial proposition into a testable, reproducible, and standardizable research field only when these relationships are quantified.

# 10. Recommended Actions for Industry

1. Stop treating "connected equipment," "historical data," or "MQTT/OPC UA support" as sufficient proof of AI readiness.
2. Complete a data-lineage inventory before discussing models, computing power, or application interfaces in any AI project.
3. Require the data schema to preserve source type, time semantics, acquisition state, and configuration version rather than storing only tag, time, and value.
4. Establish P0-P4 lineage classification and route different levels to different data tiers and AI tasks.
5. Report the lineage distribution of training, validation, and test sets to prevent a model from succeeding only on one acquisition path.
6. Preserve input windows, parameters, and algorithm versions for every aggregation, imputation, filtering, and feature-extraction operation.
7. Make event replay an acceptance condition for an AI project instead of using model accuracy as the only criterion.
8. Require AI outputs to state the evidence level and data limitations. Low-lineage data must not produce high-certainty conclusions.
9. Keep high-speed closed-loop control and safety interlocks under deterministic control systems. Data purity does not replace functional-safety validation.

# 11. Conclusion

Industrial AI does not truly lack more data. It lacks data capable of explaining where it came from. Industrial sites already possess enormous numbers of values, but as those values pass through PLCs, SCADA, gateways, messaging platforms, databases, and reports, they frequently lose identity, event time, acquisition state, configuration conditions, and transformation history. They remain readable, plottable, and modelable, but they may no longer possess the evidentiary eligibility required to support physical judgment.

The purpose of data purity is not to create another attractive score or to package one protocol as the only correct answer. It requires industry to stop equating data from all protocols, systems, and sources. It requires academia to disclose training-data lineage before reporting model accuracy. It requires AI systems to reveal the evidence level on which each judgment depends.

Modbus, MQTT, OPC UA, EtherCAT, CANopen, data-acquisition systems, and native buses can all supply industrial AI data. They cannot be treated as equivalent evidence merely because they are ultimately organized into identical fields. Different origin is not a defect. Concealing differences in origin is the danger. Low-lineage data can be used, but it must be identified, stratified, restricted, and accompanied by uncertainty. High-lineage data must demonstrate its evidentiary eligibility through traceability and replayability.

> **Final proposition.** AI may consume data from different sources, but it must not consume that data blindfolded. The first step from usable to trustworthy industrial AI is to require every record to state: Who am I? Where did I come from? What happened to me? Why should you believe me?

# References

[1] Li, X., Cheng, Y., Møller, C., & Lee, J. (2025). Data issues in industrial AI systems: A meta-review and research strategy. *Computers in Industry, 173*, 104361. https://doi.org/10.1016/j.compind.2025.104361

[2] Aras. (2024). *Spotlight on the Future 2024: Global Aras Study*. https://aras.com/en/resources/all/rep-spotlight-on-future

[3] KPMG LLP. (2025). *Agent deployment accelerates as organizations build confidence and address barriers to scale: Q3 AI Quarterly Pulse Survey*. https://kpmg.com/us/en/media/news/q3-ai-pulse.html

[4] KPMG LLP. (2025). *AI agents move beyond experimentation as leaders prepare for broader deployment: Q2 AI Quarterly Pulse Survey*. https://kpmg.com/us/en/media/news/q2-ai-pulse-2025-agents-move-beyond-experimentation.html

[5] IBM. (2025). *The true cost of poor data quality*. https://www.ibm.com/think/insights/cost-of-poor-data-quality

[6] Bayram, F., Ahmed, B. S., & Hallin, E. (2026). End-to-end data quality-driven framework for machine learning in production environment. *Heliyon, 12*(1), e44416. https://doi.org/10.1016/j.heliyon.2025.e44416

[7] Rezaei, N., & Mirtalebi, Z. (2026). Quantifying the impact of data cleaning on deep learning-based bearing fault diagnosis: A multidataset, multiarchitecture study. *Concurrency and Computation: Practice and Experience, 38*(10), e70654. https://doi.org/10.1002/cpe.70654

[8] Hramov, A. E., & Pisarchik, A. N. (2025). Big data management and quality evaluation for the implementation of AI technologies in smart manufacturing. *Applied Sciences, 15*(22), 11905. https://doi.org/10.3390/app152211905

[9] Sharp, M., & NIST Manufacturing Extension Partnership. (2025). *How to find the right balance of data for your industrial AI system*. https://www.nist.gov/blogs/manufacturing-innovation-blog/how-find-right-balance-data-your-industrial-ai-system

[10] Dadfarnia, M., & Sharp, M. (2022). *Key elements to contextualize AI-driven condition monitoring systems towards their risk-based evaluation*. National Institute of Standards and Technology. https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=933096

[11] Jiang, T., Alpcan, T., & Otto, K. (2025). A data screening framework before engaging machine learning in manufacturing. *Journal of Intelligent Manufacturing*. https://doi.org/10.1007/s10845-025-02705-2

[12] Deloitte. (2024). *2025 manufacturing industry outlook*. https://www.deloitte.com/us/en/insights/industry/manufacturing-industrial-products/manufacturing-industry-outlook/2025.html

[13] EtherCAT Technology Group. (n.d.). *EtherCAT technology*. https://www.ethercat.org/en/technology.html

[14] CAN in Automation. (n.d.). *TIME write protocol*. https://www.can-cia.org/can-knowledge/time-write-protocol

[15] OPC Foundation. (n.d.). *OPC Unified Architecture Specification, Part 4: Services, Section 7.11 DataValue*. https://reference.opcfoundation.org/specs/OPC-10000-4/7.11

[16] OASIS. (2019). *MQTT Version 5.0*. OASIS Standard. https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html

[17] NIST. (2023). *Industrial Artificial Intelligence Management and Metrology (IAIMM)*. https://www.nist.gov/programs-projects/industrial-artificial-intelligence-management-and-metrology-iaimm

---

© 2026 Embodied Worker Co., Ltd. All rights reserved.
