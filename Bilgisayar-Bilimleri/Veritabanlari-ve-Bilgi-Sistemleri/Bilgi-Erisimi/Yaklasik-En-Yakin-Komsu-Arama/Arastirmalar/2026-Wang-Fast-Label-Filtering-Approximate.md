---
research_id: doi:10.1145/3856342
title: "Fast Label-Filtering Approximate Nearest Neighbor Search via Progressive Label Set Stratification"
authors: ["Ziqi Wang", "Jingzhe Zhang", "Shuo Shen", "Wei Hu"]
year: 2026
published_date: 2026-12-10
updated_date: 2026-12-13
doi: 10.1145/3856342
arxiv: 2609.15058
url: https://doi.org/10.1145/3856342
publication: "Proceedings of the ACM on Management of Data"
publication_type: article
peer_reviewed: true
primary_technology: approximate-nearest-neighbor-search
related_technologies: []
classification_confidence: high
classification_method: deterministic
keywords: ["approximate nearest neighbor search", "label filtering", "MinHash", "edge pruning"]
source_ids: ["openalex:W7213351340"]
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

# Fast Label-Filtering Approximate Nearest Neighbor Search via Progressive Label Set Stratification

## 1. Araştırmanın özeti

> Approximate nearest neighbor search (ANNS) retrieves the most similar vectors to a query vector in high-dimensional space. Label-filtering ANNS (LFANNS) extends ANNS with a label filter that the labels of base vectors must satisfy a set relation (e.g., equality, containment, or overlap) with the query labels. Existing LFANNS indices suffer from inconsistent performance across different filter types and degraded scalability under varying label scale and distribution. In this paper, we define label-stratified similarity graph (LSSG), where edges connect neighboring vectors whose label sets fall within stratified similarity thresholds. To implement LSSG efficiently, we design an incremental insertion algorithm to prune redundant edges in both vector and label spaces, and leverage a MinHash structure to ensure scalability for large-scale labels. We analyze stepwise probabilities under explicit label models and explain why stricter label tiers reduce ineffective in-filtering expansions. Benchmark experiments show that LSSG achieves ideal optimality for equality queries, and 1.06x-92.9x and 1.08x-84.1x faster than the best competing index for containment and overlap, respectively, in query speed with identical accuracy and 0.35x index size.

*Özet kaynağı: openalex:W7213351340 — lisans: cc-by. Tam metin incelenmedi.*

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

- DOI: https://doi.org/10.1145/3856342
- arXiv: https://arxiv.org/abs/2609.15058
- OpenAlex: https://openalex.org/W7213351340
- Metadata kaynakları: openalex:W7213351340 (toplama: 2026-12-13)
