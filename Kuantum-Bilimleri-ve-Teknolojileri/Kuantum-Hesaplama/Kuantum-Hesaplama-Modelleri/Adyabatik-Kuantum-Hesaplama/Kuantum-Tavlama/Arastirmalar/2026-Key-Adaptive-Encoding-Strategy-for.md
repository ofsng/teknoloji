---
research_id: doi:10.1002/nme.70468
title: "Adaptive Encoding Strategy for Quantum Annealing in Mixed‐Variable Engineering Optimization"
authors: ["Fabian Key", "Lukas Freinberger", "Mayu Muramatsu", "Norbert Hosters"]
year: 2026
published_date: 2026-11-30
updated_date: 2026-12-02
doi: 10.1002/nme.70468
arxiv: 2603.17506
url: https://doi.org/10.1002/nme.70468
publication: "International Journal for Numerical Methods in Engineering"
publication_type: article
peer_reviewed: true
primary_technology: quantum-annealing
related_technologies: []
classification_confidence: high
classification_method: deterministic
keywords: ["quantum annealing", "mixed-variable optimization", "adaptive coding", "structural optimization", "quadratic penalty method", "bit depth"]
source_ids: ["openalex:W7138927505"]
cited_by_count: 1
content_status: abstract_only
abstract_license: cc-by
retraction_status: none_reported
related_versions: []
collected_at: 2026-12-03
last_checked_at: 2026-12-03
content_verified: false
identifier_verified: crossref
retraction_checked: 2026-12-04
---

# Adaptive Encoding Strategy for Quantum Annealing in Mixed‐Variable Engineering Optimization

## 1. Araştırmanın özeti

> Mixed discrete–continuous optimization is central to engineering design, exemplified by structural design where discrete choices interact with continuous fields such as displacement and stress. These problems are difficult due to high‐dimensional, complex search spaces. To tackle them, quantum annealing (QA) is promising, yet its native binary nature supports only discrete variables, making accurate and efficient encodings of continuous quantities a central challenge. Existing approaches either split the coupled problem, mapping discrete decisions to QA while solving continuous fields classically, or use fixed‐bit‐depth encodings. The former compromises QA's global search advantages; the latter can underrepresent dynamic range or inflate the number of binary variables, harming solution quality and scalability. In line with this, we show that simply increasing bit depth can even degrade performance on current QA hardware, underscoring the need for alternative encodings. In response, we introduce an adaptive encoding strategy for continuous variables in QA that enables efficient treatment of coupled mixed‐variable problems. To this end, we propose an update strategy for the representable ranges of the continuous variables. We demonstrate its utility by integrating it into the minimum complementary energy formulation for structural design optimization, which provides a single, coupled constrained problem over stress and design variables. We apply a quadratic penalty method where, at each iteration, we update the representation of the continuous variables while targeting the full original objective, preserving QA's global search capability. On a published structural design benchmark, namely the size optimization of a composite rod, our adaptive encoding improves solution quality by orders of magnitude under a fixed binary variable budget, demonstrating a superior precision–resource trade‐off. Since the framework generalizes beyond structural design, it offers practical guidance for encoding continuous variables for QA and indicates that adaptive representations can enhance precision on current hardware.

*Özet kaynağı: openalex:W7138927505 — lisans: cc-by. Tam metin incelenmedi.*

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
- **Kanonik konum:** [Kuantum Tavlama](../_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.1002/nme.70468
- arXiv: https://arxiv.org/abs/2603.17506
- OpenAlex: https://openalex.org/W7138927505
- Metadata kaynakları: openalex:W7138927505 (toplama: 2026-12-03)
