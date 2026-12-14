---
research_id: doi:10.1145/3856373
title: "Should Your Database Systems Use Hardware-Assisted Memory Safety Extensions in Production?"
authors: ["Ilya Meignan--Masson", "Martin Fink", "Masanori Misono", "Dimitrios Stavrakakis", "Pramod Bhatotia"]
year: 2026
published_date: 2026-12-10
updated_date: 2026-12-12
doi: 10.1145/3856373
arxiv: 2610.11525
url: https://doi.org/10.1145/3856373
publication: "Proceedings of the ACM on Management of Data"
publication_type: article
peer_reviewed: true
primary_technology: memory-safety
related_technologies: []
classification_confidence: high
classification_method: deterministic
keywords: ["memory safety", "CHERI", "database management systems", "production database", "portability"]
source_ids: ["openalex:W7221179573"]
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

# Should Your Database Systems Use Hardware-Assisted Memory Safety Extensions in Production?

## 1. Araştırmanın özeti

> Database systems are predominantly developed in unsafe languages (e.g., C/C++) to meet the performance requirements through low-level memory management, yet this reliance renders them prone to systemic memory-safety issues that compromise reliability, consistency, security, and durability. Through an extensive bug analysis of prominent database systems, we show that these memory-safety issues persist in production environments despite advancements in database testing tools. While emerging hardware-assisted extensions, such as ARM's Memory Tagging Extension (MTE) and CHERI, offer a promising mitigation path for memory safety, their practical applicability and performance overhead within the specialized constraints of database systems remain largely unexplored. In this paper, we evaluate these modern hardware extensions through the lens of what we define as the database trilemma: the fundamental trade-off between safety, performance, and portability, to determine their viability for production-grade database systems. We provide the first side-by-side comparison of MTE and CHERI across a database workload suite. Our bottom-up study spans microarchitecture, the compiler/runtime/OS stack, core data structures (ART, B+Tree, hash table, skip list, linked list, and queue), and full database systems (Redis, LevelDB, SQLite, MySQL, DuckDB, and LadyBugDB) to characterize their performance, safety guarantees, and ease of adoption. We find that while hardware extensions can offer near-deterministic protection, they introduce non-uniform performance taxes: MTE provides high portability with modest overheads (≈10%), while CHERI delivers superior safety guarantees with higher performance penalties (20–60%) and significant porting effort. Our study equips database systems architects with an actionable guide towards building the next generation of reliable, secure databases using hardware-assisted safety mechanisms.

*Özet kaynağı: openalex:W7221179573 — lisans: cc-by. Tam metin incelenmedi.*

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
- **Kanonik konum:** [Bellek Güvenliği](../_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.1145/3856373
- arXiv: https://arxiv.org/abs/2610.11525
- OpenAlex: https://openalex.org/W7221179573
- Metadata kaynakları: openalex:W7221179573 (toplama: 2026-12-13)
