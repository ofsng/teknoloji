---
research_id: doi:10.3390/ai7120519
title: "Adaptive Context–Morphology Gating and Grammatical Constraints for Neural Morphological Analysis of Uzbek"
authors: ["O.R. Yusupov", "Ulugbek Salaev", "Abdusattor Babayarov", "Sherzod Kholikulov"]
year: 2026
published_date: 2026-12-03
updated_date: 2026-12-05
doi: 10.3390/ai7120519
arxiv:
url: https://doi.org/10.3390/ai7120519
publication: AI
publication_type: article
peer_reviewed: true
primary_technology: morphological-analysis
related_technologies: []
classification_confidence: high
classification_method: deterministic
keywords: ["morphological analysis", "agglutinative languages", "lemmatization", "data sparsity"]
source_ids: ["openalex:W7242411519"]
cited_by_count: 0
content_status: abstract_only
abstract_license: cc-by
retraction_status: none_reported
related_versions: []
collected_at: 2026-12-06
last_checked_at: 2026-12-06
content_verified: false
identifier_verified: crossref
retraction_checked: 2026-12-07
---

# Adaptive Context–Morphology Gating and Grammatical Constraints for Neural Morphological Analysis of Uzbek

## 1. Araştırmanın özeti

> Morphological analysis of agglutinative languages requires a model to capture both subword structure and sentence-level context while avoiding grammatically incompatible feature combinations. This problem is particularly challenging for Uzbek, where richly inflected surface forms, lexical ambiguity, and limited manually verified morphological data increase data sparsity and out-of-vocabulary (OOV) errors. This study proposes a multi-task neural architecture for Uzbek morphological analysis that combines a character-level convolutional encoder with a compact Transformer context encoder through an adaptive context–morphology gating mechanism. The fused representation is used for joint prediction of morphological attributes and character-level lemmatization. In addition, a grammatical compatibility regularizer is introduced to discourage structurally invalid combinations of part-of-speech (POS) and morphological features. To address data leakage and annotation-quality concerns, the experimental protocol separates a deduplicated Gold subset comprising treebank-derived and template-generated sentences from a larger automatically enriched Silver subset. The Gold data are used for supervised fine-tuning and evaluation, whereas Silver data are used only for curriculum pretraining. Evaluation is conducted over five paired stratified repetitions, with identical data partitions used across model variants within each repetition. The full curriculum-trained model achieves 58.53±1.81% Strict Bundle Exact Match, 79.86±0.98% Active-Feature Exact Match, 60.12±1.77% lemma exact match, and 66.17±2.81% POS Macro-F1. Compared with context-only, morphology-only, and simple concatenation variants, the adaptive fusion model improves Strict Bundle Exact Match by 2.87, 2.82, and 3.91 percentage points, respectively. Removing the grammatical compatibility constraint increases the invalid combination rate from 3.62% to 6.64%, corresponding to an approximately 45.5% relative reduction when the constraint is used, while also decreasing Strict Bundle Exact Match by 1.96 percentage points. Curriculum pretraining improves Strict Bundle Exact Match by 5.66 percentage points over Gold-only training. Gate analyses further reveal systematic variation with lexical novelty and token length: OOV tokens consistently receive lower gate values than Gold-training-seen tokens, and the mean gate decreases from 0.457 for short tokens to 0.336 for tokens of nine or more characters. These findings show that adaptive representation fusion and explicit grammatical constraints provide complementary benefits for joint morphological prediction in a low-resource agglutinative setting.

*Özet kaynağı: openalex:W7242411519 — lisans: cc-by. Tam metin incelenmedi.*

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
- **Kanonik konum:** [Biçimbilimsel Analiz](../_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.3390/ai7120519
- OpenAlex: https://openalex.org/W7242411519
- Metadata kaynakları: openalex:W7242411519 (toplama: 2026-12-06)
