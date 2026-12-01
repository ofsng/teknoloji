---
research_id: doi:10.1371/journal.pone.0362298
title: "HeteroGrad-DT: Gradient Flow Transformer for heterogeneous multi-task offline reinforcement learning"
authors: ["Ye Wang", "Donghui Ma", "Jiang Li", "Lihong Guo"]
year: 2026
published_date: 2026-11-11
updated_date: 2026-11-20
doi: 10.1371/journal.pone.0362298
arxiv:
url: https://doi.org/10.1371/journal.pone.0362298
publication: "PLoS ONE"
publication_type: article
peer_reviewed: true
primary_technology: offline-reinforcement-learning
related_technologies: []
classification_confidence: high
classification_method: deterministic
keywords: ["offline reinforcement learning", "decision transformer", "gradient interference", "robot control", "DeepMind Control Suite"]
source_ids: ["openalex:W7225783778"]
cited_by_count: 0
content_status: abstract_only
abstract_license: cc-by
retraction_status: none_reported
related_versions: []
collected_at: 2026-11-30
last_checked_at: 2026-11-30
content_verified: false
identifier_verified: crossref
retraction_checked: 2026-12-01
---

# HeteroGrad-DT: Gradient Flow Transformer for heterogeneous multi-task offline reinforcement learning

## 1. Araştırmanın özeti

> Offline reinforcement learning enables policy learning from static datasets without online exploration, making it particularly suitable for robotic control under safety and data constraints. Decision Transformer recasts offline reinforcement learning as conditional sequence modeling. Extending it to heterogeneous multi-task settings is challenging because task representations and dynamics differ, while joint training can suffer from destructive gradient interference. To address these challenges, we present HeteroGrad-DT, an integrated framework that employs task-specific tokenizers and decoupled prediction heads to retain task-native input and output dimensionality at the model interfaces while learning a shared sequence backbone. It further introduces a Gradient Flow Transformer that periodically coordinates cross-task updates using fixed-dimensional task statistics, compact summaries of shared-backbone gradients accumulated within the current synchronization interval, and an alignment-based coordination objective, rather than relying only on stepwise projection or static regularization. Experiments on the DeepMind Control Suite with up to 30 tasks show that HeteroGrad-DT improves average normalized return over representative multi-task methods. In the 30-task setting, it achieves a 32.3% relative improvement over standard training with a shared backbone and an 8.6% gain over a representative gradient-conflict mitigation baseline using the same task-aware interfaces. Ablation, mechanism, and sensitivity analyses further support complementary benefits from task-aware interfaces and gradient coordination in the evaluated settings.

*Özet kaynağı: openalex:W7225783778 — lisans: cc-by. Tam metin incelenmedi.*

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
- **Kanonik konum:** [Çevrimdışı Pekiştirmeli Öğrenme](../_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.1371/journal.pone.0362298
- OpenAlex: https://openalex.org/W7225783778
- Metadata kaynakları: openalex:W7225783778 (toplama: 2026-11-30)
