---
research_id: doi:10.1007/s44336-026-00049-w
title: "BiSelect: bias-corrected two-stage token pruning for efficient vision-language-action models"
authors: ["Yuli Zhu", "Jing Zhi", "Chenyou Fan", "Siyuan Yang", "Chenjia Bai"]
year: 2026
published_date: 2026-12-07
updated_date: 2026-12-10
doi: 10.1007/s44336-026-00049-w
arxiv:
url: https://doi.org/10.1007/s44336-026-00049-w
publication: Vicinagearth.
publication_type: article
peer_reviewed: true
primary_technology: vision-language-action-models
related_technologies: []
classification_confidence: high
classification_method: deterministic
keywords: ["vision-language-action models", "token pruning", "farthest point sampling", "robotic manipulation", "action generation", "inference efficiency", "real-time deployment"]
source_ids: ["openalex:W7247689322"]
cited_by_count: 0
content_status: abstract_only
abstract_license: cc-by
retraction_status: none_reported
related_versions: []
collected_at: 2026-12-10
last_checked_at: 2026-12-10
content_verified: false
identifier_verified: crossref
retraction_checked: 2026-12-11
---

# BiSelect: bias-corrected two-stage token pruning for efficient vision-language-action models

## 1. Araştırmanın özeti

> Vision-Language-Action Models (VLAs) exhibit remarkable potential for robotic manipulation by integrating visual and linguistic reasoning for action generation. However, their real-time deployment is limited by the computational overhead and latency of processing numerous visual tokens. Existing acceleration methods often introduce auxiliary modules with non-negligible overhead or require extensive hyperparameter tuning, limiting generalization across VLAs. We propose BiSelect, a plug-and-play, two-stage token pruning framework that retains 25% of visual tokens for subsequent LLM layers while preserving task performance. Stage I computes task-relevance scores from text queries and visual keys before positional encoding to correct positional bias, retaining the top 50% of visual tokens. Stage II removes 50% of the remaining tokens through farthest point sampling to preserve semantic diversity with minimal overhead. Experiments on OpenVLA, OpenVLA-OFT, CogACT, and $$\pi _{0.5}$$ π 0.5 across LIBERO and SIMPLER demonstrate that BiSelect achieves up to a $$2.79\times$$ 2.79 × reduction in floating-point operations (FLOPs) and a $$1.34\times$$ 1.34 × end-to-end latency speedup while maintaining success rates comparable to vanilla models. Real-world experiments further demonstrate improved inference efficiency and responsiveness, increasing the average success rate by 18 percentage points.

*Özet kaynağı: openalex:W7247689322 — lisans: cc-by. Tam metin incelenmedi.*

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
- **Kanonik konum:** [Görü-Dil-Eylem Modelleri](../_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.1007/s44336-026-00049-w
- OpenAlex: https://openalex.org/W7247689322
- Metadata kaynakları: openalex:W7247689322 (toplama: 2026-12-10)
