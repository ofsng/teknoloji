---
research_id: "doi:10.46298/lmcs-22(4:25)2026"
title: "Evaluating Massively Parallel Algorithms for DFA Minimisation, Equivalence Checking and Inclusion Checking"
authors: ["Jan Heemstra", "Jan Martens", "Anton Wijs"]
year: 2026
published_date: 2026-12-02
updated_date: 2026-12-04
doi: "10.46298/lmcs-22(4:25)2026"
arxiv: 2508.20735
url: "https://doi.org/10.46298/lmcs-22(4:25)2026"
publication: "Logical Methods in Computer Science"
publication_type: article
peer_reviewed: true
primary_technology: parallel-algorithms
related_technologies: ["finite-automata"]
classification_confidence: high
classification_method: deterministic
keywords: ["deterministic finite automata", "massively parallel algorithms", "GPU parallelization", "partition refinement", "Hopcroft-Karp algorithm", "model checking"]
source_ids: ["openalex:W4414449471"]
cited_by_count: 1
content_status: abstract_only
abstract_license: cc-by
retraction_status: none_reported
related_versions: [{"relation": "preprint", "doi": "2508.20735v2", "source": "crossref"}, {"relation": "preprint", "doi": "2508.20735v1", "source": "crossref"}]
collected_at: 2026-12-05
last_checked_at: 2026-12-05
content_verified: false
identifier_verified: crossref
retraction_checked: 2026-12-06
---

# Evaluating Massively Parallel Algorithms for DFA Minimisation, Equivalence Checking and Inclusion Checking

## 1. Araştırmanın özeti

> We study parallel algorithms for the minimisation and equivalence checking of Deterministic Finite Automata (DFAs). Regarding DFA minimisation, we implement four different massively parallel algorithms on Graphics Processing Units (GPUs). Our results confirm the expectations that the algorithm with the theoretically best time complexity is not practically suitable to run on GPUs due to the large amount of resources needed. We empirically verify that parallel partition refinement algorithms from the literature perform better in practice, even though their time complexity is worse. Furthermore, we introduce a novel algorithm based on partition refinement with an extra parallel partial transitive closure step and show that on specific benchmarks it has better run-time complexity and performs better in practice. In addition, we address checking the language equivalence and inclusion of two DFAs. We consider the Hopcroft-Karp algorithm, and explain how a variant of it can be parallelised for GPUs. We note that these problems can be encoded for the GPU-accelerated model checker GPUexplore, allowing the use its lockless hash table and fine-grained parallel work distribution mechanism.

*Özet kaynağı: openalex:W4414449471 — lisans: cc-by. Tam metin incelenmedi.*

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
- **Kanonik konum:** [Paralel Algoritmalar](../_index.md)
- **İlişkili:** [Sonlu Otomatlar](../../../Hesaplama-Kurami/Bicimsel-Diller-ve-Otomatlar/Sonlu-Otomatlar/_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.46298/lmcs-22(4:25)2026
- arXiv: https://arxiv.org/abs/2508.20735
- OpenAlex: https://openalex.org/W4414449471
- Metadata kaynakları: openalex:W4414449471 (toplama: 2026-12-05)
