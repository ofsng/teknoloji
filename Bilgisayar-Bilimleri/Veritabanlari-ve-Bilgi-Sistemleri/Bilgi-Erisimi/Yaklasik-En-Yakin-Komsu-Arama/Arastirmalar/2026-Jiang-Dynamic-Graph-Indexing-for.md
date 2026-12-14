---
research_id: doi:10.1145/3856330
title: "Dynamic Graph Indexing for Label-Filtered Approximate Nearest Neighbor Search"
authors: ["Mengxu Jiang", "Zhi Yang", "Fangyuan Zhang", "Yin Yang", "Sibo Wang"]
year: 2026
published_date: 2026-12-10
updated_date: 2026-12-13
doi: 10.1145/3856330
arxiv: 2611.12539
url: https://doi.org/10.1145/3856330
publication: "Proceedings of the ACM on Management of Data"
publication_type: article
peer_reviewed: true
primary_technology: approximate-nearest-neighbor-search
related_technologies: []
classification_confidence: high
classification_method: deterministic
keywords: ["approximate nearest neighbor search", "HNSW", "composite index", "index maintenance", "selective filtering"]
source_ids: ["openalex:W7225696892"]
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

# Dynamic Graph Indexing for Label-Filtered Approximate Nearest Neighbor Search

## 1. Araştırmanın özeti

> Approximate nearest neighbor search (ANNS) over high-dimensional vectors is a core primitive in modern retrieval systems. In practice, objects are often also associated with labels (e.g., attributes or keywords), and retrieval must combine vector similarity with explicit label-based filtering, giving rise to label-filtered ANNS. This task is challenging because label filtering and ANNS favor very different index structures, selective filters fragment the admissible search space, and updates complicate index maintenance. To address these challenges, we propose DYLAN, a dynamic composite index for label-filtered ANNS supporting containment, overlap, and their conjunctions and disjunctions. DYLAN organizes label sets by shared prefixes in a frequency-ordered trie and selectively shares HNSW-style graph indices across trie-induced subsets, so that each trie region has a constant-factor covering index while each object participates in only logarithmically many indices. To mitigate fragmentation, DYLAN performs a cross-region multi-graph search that exploits ancestor-level indices as bridges between otherwise isolated trie regions. To support insertions, it adopts a threshold-based maintenance scheme that rebuilds shared indices only when necessary, yielding low amortized update cost. Extensive experiments with real data show that DYLAN consistently improves query throughput at comparable recall, by up to two orders of magnitude on challenging label-rich datasets, while retaining competitive memory, construction, and update costs.

*Özet kaynağı: openalex:W7225696892 — lisans: cc-by. Tam metin incelenmedi.*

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

- DOI: https://doi.org/10.1145/3856330
- arXiv: https://arxiv.org/abs/2611.12539
- OpenAlex: https://openalex.org/W7225696892
- Metadata kaynakları: openalex:W7225696892 (toplama: 2026-12-13)
