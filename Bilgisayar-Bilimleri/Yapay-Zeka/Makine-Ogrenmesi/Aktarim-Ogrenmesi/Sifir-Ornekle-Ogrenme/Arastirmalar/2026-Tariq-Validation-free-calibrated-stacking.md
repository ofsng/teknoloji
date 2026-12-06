---
research_id: doi:10.1016/j.neucom.2026.135842
title: "VF-CS: Validation-free calibrated stacking via a quantile-gap estimator for generalized zero-shot learning"
authors: ["Umair Tariq", "Abdel‐Rahman H. Tawil", "Abdallah Tubaishat"]
year: 2026
published_date: 2026-12-02
updated_date: 2026-12-05
doi: 10.1016/j.neucom.2026.135842
arxiv:
url: https://doi.org/10.1016/j.neucom.2026.135842
publication: Neurocomputing
publication_type: article
peer_reviewed: true
primary_technology: zero-shot-learning
related_technologies: []
classification_confidence: high
classification_method: deterministic
keywords: ["generalized zero-shot learning", "bias correction", "extreme value distribution", "cross-validation", "pre-registered analysis"]
source_ids: ["openalex:W7242206176"]
cited_by_count: 0
content_status: abstract_only
abstract_license: cc-by
retraction_status: none_reported
related_versions: []
collected_at: 2026-12-05
last_checked_at: 2026-12-05
content_verified: false
identifier_verified: crossref
retraction_checked: 2026-12-06
---

# VF-CS: Validation-free calibrated stacking via a quantile-gap estimator for generalized zero-shot learning

## 1. Araştırmanın özeti

> Calibrated stacking (CS), a single validation-tuned bias subtracted from seen-class scores, is a near-universal but costly component of generalized zero-shot learning (GZSL): tuning it requires labelled validation data and a full grid search. We introduce Validation-Free Calibrated Stacking (VF-CS), a closed-form calibration heuristic that sets the CS bias from the upper quantile of the per-query top-1 seen-versus-unseen score gap, requiring neither validation labels nor a grid search. On nine audio-visual GZSL cells spanning two model families (AVCA and ClipClap-GZSL) and three datasets, the fully deployable inductive form of VF-CS matches the GZSL harmonic mean (HM) of grid-tuned CS in seven of nine cells under a pre-registered Holm-corrected paired bootstrap, against three of nine for a mean-gap estimator, at of the cost of a validation sweep. We explain why the upper quantile is more robust than the mean: the mean of the top-1 gap is dragged down, and in two cells inverted in sign, by queries whose ground-truth class is not already ranked first, precisely the queries a calibration bias must act on. We further contribute decompose.py , a model-agnostic diagnostic that cross-fits per-class corrections to separate a cross-validated statistical ceiling from an inflated, in-sample one, and a quantitative account of an order-statistic bias in top-1 gap estimators that grows monotonically with the seen/unseen class-cardinality ratio and that we match against an analytic extreme-value prediction. Using the diagnostic under a single declared protocol, we find that full-fit oracles substantially overstate the headroom that survives cross-validation, confirmed in a synthetic setting where the optimal correction is known by construction, while the cross-fit headroom that remains is positive but modest in audio-visual GZSL and substantially larger in image GZSL, a difference of magnitude rather than of kind. The confirmatory analysis of VF-CS, including its quantile level, gate and decision rule, was pre-registered before that comparison was run;Section 5.3 states precisely which analyses were pre-registered before any examination of the underlying data and which were not. We report every attempted comparison, including those that failed their gates.

*Özet kaynağı: openalex:W7242206176 — lisans: cc-by. Tam metin incelenmedi.*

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
- **Kanonik konum:** [Sıfır Örnekle Öğrenme](../_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.1016/j.neucom.2026.135842
- OpenAlex: https://openalex.org/W7242206176
- Metadata kaynakları: openalex:W7242206176 (toplama: 2026-12-05)
