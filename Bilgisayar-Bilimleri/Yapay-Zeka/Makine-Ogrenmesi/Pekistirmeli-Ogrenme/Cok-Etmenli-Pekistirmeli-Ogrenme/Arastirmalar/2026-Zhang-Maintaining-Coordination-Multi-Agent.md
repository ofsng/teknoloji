---
research_id: doi:10.3390/app162111031
title: "Maintaining Coordination in Multi-Agent Reinforcement Learning Under Pairwise Asynchronous Link Failures Through Cached-Message Reuse"
authors: ["Peiying Zhang", "Jun Yu", "Lizhuang Tan", "Konstantin Igorevich Kostromitin", "Jian Wang", "Shuqing He"]
year: 2026
published_date: 2026-11-07
updated_date: 2026-12-10
doi: 10.3390/app162111031
arxiv:
url: https://doi.org/10.3390/app162111031
publication: "Applied Sciences"
publication_type: article
peer_reviewed: true
primary_technology: multi-agent-reinforcement-learning
related_technologies: []
classification_confidence: high
classification_method: deterministic
keywords: ["multi-agent reinforcement learning", "coordination", "link failure", "dynamic graphs", "neighbor aggregation", "graph neural networks", "attention mechanism", "cooperative navigation"]
source_ids: ["openalex:W7225631550"]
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

# Maintaining Coordination in Multi-Agent Reinforcement Learning Under Pairwise Asynchronous Link Failures Through Cached-Message Reuse

## 1. Araştırmanın özeti

> Cooperative multi-agent reinforcement learning (MARL) relies on communication when local observations are incomplete. Pairwise asynchronous link failures interrupt different directed links at different times and remove part of the information used for coordination. This paper studies whether agents can maintain coordination by reusing the latest message received from each unavailable neighbor. We propose Temporal Graph-based Neighbor Aggregation with Age-Penalized Communication (TGN-APC). Each agent stores one message per neighbor and limits reuse by message age. TGN-APC reuses a valid cached message and subtracts an age penalty from its attention score. We evaluate the method on the Vectorized Multi-Agent Simulator Navigation task with ten independent training seeds. Cache reuse significantly improves return and team completion over direct one-hop communication under short and long failure bursts. An age penalty coefficient of 0.10 does not significantly improve on cache reuse without an age term. Matched validation-based coefficient selection shows no significant difference between score penalization and exponential content scaling after multiple-testing correction. A two-hop current-message variant gives the highest long-burst return, but it uses about 83% more active transmissions than TGN-APC. These results support cached-message reuse for the tested task and failure model. They do not establish a separate performance gain from the selected age penalty.

*Özet kaynağı: openalex:W7225631550 — lisans: cc-by. Tam metin incelenmedi.*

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
- **Kanonik konum:** [Çok Etmenli Pekiştirmeli Öğrenme](../_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.3390/app162111031
- OpenAlex: https://openalex.org/W7225631550
- Metadata kaynakları: openalex:W7225631550 (toplama: 2026-12-10)
