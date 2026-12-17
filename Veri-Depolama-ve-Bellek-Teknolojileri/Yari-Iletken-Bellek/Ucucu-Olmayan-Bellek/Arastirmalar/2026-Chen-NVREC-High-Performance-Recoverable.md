---
research_id: doi:10.1145/3829361
title: "NVREC: A High-Performance Recoverable Recommendation System for Non-Volatile Memory"
authors: ["Ping Chen", "Shuibing He", "Peiyi Hong", "Xuechen Zhang", "Siling Yang", "Tong Wu", "Gang Chen", "Xian‐He Sun"]
year: 2026
published_date: 2026-12-14
updated_date: 2026-12-16
doi: 10.1145/3829361
arxiv:
url: https://doi.org/10.1145/3829361
publication: "ACM Transactions on Storage"
publication_type: article
peer_reviewed: true
primary_technology: non-volatile-memory
related_technologies: ["volatile-memory", "solid-state-drives"]
classification_confidence: high
classification_method: deterministic
keywords: ["recommender systems", "non-volatile memory", "crash recovery", "fine-grained parallelism", "solid-state drives"]
source_ids: ["openalex:W7167690725"]
cited_by_count: 0
content_status: abstract_only
abstract_license: cc-by
retraction_status: none_reported
related_versions: []
collected_at: 2026-12-17
last_checked_at: 2026-12-17
content_verified: false
identifier_verified: crossref
---

# NVREC: A High-Performance Recoverable Recommendation System for Non-Volatile Memory

## 1. Araştırmanın özeti

> Current recommendation systems are designed with the assumption that computer memory is volatile. Thus, they periodically execute checkpointing operations to save model weights and embeddings to slower solid-state drives (SSDs) for failure recovery. Such designs cannot leverage the unique characteristics of non-volatile memory (NVM). This article proposes a new recommendation model training framework called NVrec, which uses a hybrid memory system consisting of DRAM and NVM to support computing and in-memory checkpointing. NVrec proposes three recommendation-oriented techniques. (1) It partitions embeddings so that only popular vectors are placed in DRAM to hide NVM-induced latency. (2) It maintains a dual-version scheme for in-memory checkpointing: each vector in NVM alternates between a persistent version for crash recovery and a runtime version for training updates. (3) It employs fine-grained parallelism to hide the checkpointing overhead of model parameters in DRAM and GPU. Our experiments demonstrate that NVrec improves recommendation-model training throughput by 1.05×-6.85× and the checkpointing process by more than 5× compared with existing models when evaluated on the synthetic and real-world datasets.

*Özet kaynağı: openalex:W7167690725 — lisans: cc-by. Tam metin incelenmedi.*

## 2. Ele aldığı problem

_Tam metin incelenmedi; bu bölüm yalnızca doğrulanabilir kaynakla doldurulabilir._

## 3. Kullanılan yöntem

_Tam metin incelenmedi; bu bölüm yalnızca doğrulanabilir kaynakla doldurulabilir._

## 4. Temel bulgular

_Tam metin incelenmedi; bu bölüm yalnızca doğrulanabilir kaynakla doldurulabilir._

## 5. Teknik katkıları

_Tam metin incelenmedi; bu bölüm yalnızca doğrulanabilir kaynakla doldurulabilir._

## 6. Sınırlılıklar

_Tam metin incelenmedi; bu bölüm yalnızca doğrulanabilir kaynakla doldurulabilir._

## 7. İlişkili teknolojiler

<!-- AUTO:TECH:BEGIN (otomatik; elle düzenlemeyin) -->
- **Kanonik konum:** [Uçucu Olmayan Bellek](../_index.md)
- **İlişkili:** [Uçucu Bellek](../../Ucucu-Bellek/_index.md), [Katı Hal Sürücüleri](../../../Depolama-Cihazlari-ve-Arayuzleri/Kati-Hal-Suruculeri/_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.1145/3829361
- OpenAlex: https://openalex.org/W7167690725
- Metadata kaynakları: openalex:W7167690725 (toplama: 2026-12-17)
