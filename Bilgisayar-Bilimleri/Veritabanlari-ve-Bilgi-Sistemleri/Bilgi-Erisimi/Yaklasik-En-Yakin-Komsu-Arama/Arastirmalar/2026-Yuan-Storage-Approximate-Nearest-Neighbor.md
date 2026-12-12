---
research_id: doi:10.1145/3873155
title: "An In-Storage Approximate Nearest Neighbor Search Accelerator with Product Quantization"
authors: ["Jingrui Yuan", "Qinggang Wang", "Jianhui Yue", "Xiaofei Liao", "Shunsen Lv", "Hai Jin", "Jingling Xue"]
year: 2026
published_date: 2026-12-08
updated_date: 2026-12-10
doi: 10.1145/3873155
arxiv:
url: https://doi.org/10.1145/3873155
publication: "ACM Transactions on Architecture and Code Optimization"
publication_type: article
peer_reviewed: true
primary_technology: approximate-nearest-neighbor-search
related_technologies: ["retrieval-augmented-generation", "large-language-models"]
classification_confidence: high
classification_method: deterministic
keywords: ["approximate nearest neighbor search", "product quantization", "retrieval-augmented generation", "large language models"]
source_ids: ["openalex:W7248834598"]
cited_by_count: 0
content_status: abstract_only
abstract_license: cc-by
retraction_status: none_reported
related_versions: []
collected_at: 2026-12-11
last_checked_at: 2026-12-11
content_verified: false
identifier_verified: crossref
retraction_checked: 2026-12-12
---

# An In-Storage Approximate Nearest Neighbor Search Accelerator with Product Quantization

## 1. Araştırmanın özeti

> Approximate nearest neighbor search (ANNS) is a key primitive in vector datasets and machine learning applications, including retrieval-augmented generation (RAG) for large language models (LLMs). In-storage ANNS accelerators mitigate the I/O bottleneck of SSD-based systems by moving computation closer to data. However, existing designs primarily reduce data movement distance while leaving the data transfer volume largely unchanged, resulting in substantial intra-SSD data movement overhead and suboptimal query latency. This paper observes that minimizing data movement in in-storage ANNS requires jointly optimizing three factors: data transfer volume, page-level access granularity, and data locality. We explore product quantization (PQ) to reduce data transfer volume, but show that directly applying PQ is ineffective due to two challenges: (1) the mismatch between page-granularity storage and fine-grained vector access, leading to excessive page accesses, and (2) limited SSD DRAM capacity, which prevents caching all compressed vectors. To address these challenges, we propose NPSearch, an in-storage ANNS accelerator that co-designs data representation, layout, and memory placement to minimize intra-SSD data movement. NPSearch introduces (1) a plane-level approximate distance computation that reduces data transfer volume by operating directly on PQ-compressed vectors within flash planes, (2) a neighbor-centric data layout that improves page-level locality by packing neighbors into fewer pages, and (3) a differential PQ-vector placement strategy that selectively caches frequently accessed PQ-compressed vectors in SSD DRAM, converting costly flash accesses into fast DRAM accesses. Experimental results on billion-scale datasets show that NPSearch achieves up to 46.82 × speedup over a state-of-the-art SSD-based ANNS system and up to 1.58 × over the best-performing in-storage ANNS accelerator, while maintaining comparable accuracy.

*Özet kaynağı: openalex:W7248834598 — lisans: cc-by. Tam metin incelenmedi.*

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
- **İlişkili:** [Erişimle Zenginleştirilmiş Üretim](../../../../Yapay-Zeka/Makine-Ogrenmesi/Temel-Modeller/Buyuk-Dil-Modelleri/Erisimle-Zenginlestirilmis-Uretim/_index.md), [Büyük Dil Modelleri](../../../../Yapay-Zeka/Makine-Ogrenmesi/Temel-Modeller/Buyuk-Dil-Modelleri/_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.1145/3873155
- OpenAlex: https://openalex.org/W7248834598
- Metadata kaynakları: openalex:W7248834598 (toplama: 2026-12-11)
