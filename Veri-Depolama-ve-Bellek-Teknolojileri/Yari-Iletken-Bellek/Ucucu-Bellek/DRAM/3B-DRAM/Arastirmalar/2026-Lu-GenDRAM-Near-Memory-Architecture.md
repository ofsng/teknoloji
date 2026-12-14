---
research_id: doi:10.1145/3873117
title: "GenDRAM: A Near-Memory Architecture on Monolithic 3D DRAM for Dynamic Programming Workloads"
authors: ["Tsung-Han Lu", "Weihong Xu", "Tajana Rosing"]
year: 2026
published_date: 2026-12-11
updated_date: 2026-12-13
doi: 10.1145/3873117
arxiv: 2602.23828
url: https://doi.org/10.1145/3873117
publication: "ACM Transactions on Embedded Computing Systems"
publication_type: article
peer_reviewed: true
primary_technology: 3d-dram
related_technologies: ["dynamic-programming"]
classification_confidence: high
classification_method: deterministic
keywords: ["all-pairs shortest paths", "genomic sequence alignment", "graph analysis", "energy efficiency"]
source_ids: ["openalex:W7133205952"]
cited_by_count: 3
content_status: abstract_only
abstract_license: cc-by
retraction_status: none_reported
related_versions: []
collected_at: 2026-12-14
last_checked_at: 2026-12-14
content_verified: false
identifier_verified: crossref
---

# GenDRAM: A Near-Memory Architecture on Monolithic 3D DRAM for Dynamic Programming Workloads

## 1. Araştırmanın özeti

> Dynamic programming (DP) algorithms, such as All-Pairs Shortest Path (APSP) and genomic sequence alignment, are fundamental to many scientific domains but are severely bottlenecked by data movement on conventional architectures. While Processing-Near-Memory (PNM) offers a promising solution, existing accelerators often address only a fraction of the workflow, creating new system-level bottlenecks in host-accelerator communication and off-chip data streaming. In this work, we propose GenDRAM, a massively parallel PNM accelerator that overcomes these limitations. GenDRAM leverages the immense capacity and internal bandwidth of monolithic 3D DRAM (M3D DRAM) to integrate entire data-intensive pipelines, such as the full genomics workflow from seeding to alignment, onto a single heterogeneous chip. At its core is a novel architecture featuring specialized Search PUs for memory-intensive tasks and universal, multiplier-less Compute PUs for diverse DP calculations. This is enabled by a 3D-aware data mapping strategy that exploits the tiered latency of M3D DRAM for performance optimization. GenDRAM achieves a transformative performance leap, outperforming GPU systems by over 68 × on APSP and over 22 × on the end-to-end genomics pipelines. Furthermore, GenDRAM transcends the limitations of existing domain-specific accelerators, delivering a 15 × throughput advantage for sequence alignment [43] and a 20 × improvement in energy efficiency for graph analytics [6].

*Özet kaynağı: openalex:W7133205952 — lisans: cc-by. Tam metin incelenmedi.*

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
- **Kanonik konum:** [3B DRAM](../_index.md)
- **İlişkili:** [Dinamik Programlama](../../../../../../Matematik-ve-Hesaplamali-Bilimler/Optimizasyon/Dinamik-Programlama/_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.1145/3873117
- arXiv: https://arxiv.org/abs/2602.23828
- OpenAlex: https://openalex.org/W7133205952
- Metadata kaynakları: openalex:W7133205952 (toplama: 2026-12-14)
