---
research_id: doi:10.1145/3856376
title: "TITAN: A High-Throughput Distributed System for Approximate Nearest Neighbor Search on Large-scale Datasets"
authors: ["Ziyi Li", "Angjun Lin", "Yuhao Lin", "Quanqing Xu", "Ruixuan Zhang", "Yuanyuan Zhu", "Jiawei Jiang", "Xiao Yan"]
year: 2026
published_date: 2026-12-10
updated_date: 2026-12-12
doi: 10.1145/3856376
arxiv:
url: https://doi.org/10.1145/3856376
publication: "Proceedings of the ACM on Management of Data"
publication_type: article
peer_reviewed: true
primary_technology: approximate-nearest-neighbor-search
related_technologies: []
classification_confidence: high
classification_method: deterministic
keywords: ["approximate nearest neighbor search", "Titan", "data partitioning", "query routing", "scalability"]
source_ids: ["openalex:W7250271774"]
cited_by_count: 0
content_status: abstract_only
abstract_license: cc-by
retraction_status: none_reported
related_versions: []
collected_at: 2026-12-13
last_checked_at: 2026-12-13
content_verified: false
identifier_verified: crossref
retraction_checked: 2026-12-14
---

# TITAN: A High-Throughput Distributed System for Approximate Nearest Neighbor Search on Large-scale Datasets

## 1. Araştırmanın özeti

> Approximate nearest neighbor search (ANNS) underlies many applications such as information retrieval, recommendation systems, and retrieval-augmented generation. As datasets scale to millions and even billions of vectors, distributed ANNS becomes essential but faces fundamental challenges due to excessive worker access and wasted local computation. To tackle these challenges, we propose TITAN, a distributed vector search system that co-designs data partitioning, query routing, and local search. The key designs include: (1) a two-tier architecture in which a global meta-index routes each query to a small set of workers, whose local sub-indexes on each worker conduct local search, (2) a graph-topology-aware overlapping partitioning strategy and an angular-based bucket pruning algorithm to reduce worker accesses, and (3) a hybrid sub-index that adaptively selects between searching the IVF and proximity graph indexes to reduce per-worker computation. Evaluation on 5 diverse datasets, together with an additional billion-scale evaluation on SIFT1B shows that TITAN improves query throughput by up to 4.52× over 6 SOTA baselines and achieves near-linear scalability.

*Özet kaynağı: openalex:W7250271774 — lisans: cc-by. Tam metin incelenmedi.*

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
- **Kanonik konum:** [Yaklaşık En Yakın Komşu Arama](../_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.1145/3856376
- OpenAlex: https://openalex.org/W7250271774
- Metadata kaynakları: openalex:W7250271774 (toplama: 2026-12-13)
