---
research_id: doi:10.3390/sym18122034
title: "Orchestrator–Expert Multi-Agent Reinforcement Learning for Cyber Network Defense"
authors: ["Hua Huang", "Weite Liu", "Fuyang Wei", "Haizhuang Liu", "Haobo Zhao"]
year: 2026
published_date: 2026-12-03
updated_date: 2026-12-07
doi: 10.3390/sym18122034
arxiv:
url: https://doi.org/10.3390/sym18122034
publication: Symmetry
publication_type: article
peer_reviewed: true
primary_technology: multi-agent-reinforcement-learning
related_technologies: []
classification_confidence: high
classification_method: deterministic
keywords: ["multi-agent reinforcement learning", "task scheduling", "target selection", "decentralized decision-making"]
source_ids: ["openalex:W7242376970"]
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

# Orchestrator–Expert Multi-Agent Reinforcement Learning for Cyber Network Defense

## 1. Araştırmanın özeti

> Distributed cyber network defense presents complex decision-making challenges for reinforcement learning. As networks expand, the action space grows rapidly, making policy exploration and convergence more difficult. Security events and defensive operations may also span multiple time steps, so defense performance depends on both action selection and task timing and execution order. Existing studies primarily address task or policy decomposition, while the distinct roles of task scheduling and target selection remain insufficiently differentiated. We find that treating task scheduling and specific target selection as separate decision components can reduce the complexity of policy exploration and enable better optimization of when and in what order defensive tasks are executed. Motivated by this insight, we propose an orchestrator–expert multi-agent reinforcement learning framework. Task-specific experts generate concrete operation–target proposals from relevant observations. The orchestrator combines the mission phase, demand summaries, and proposal features to score candidate calls and select tasks under action constraints. Continuously updated historical information tracks unresolved security issues and task states to support defensive decisions across time steps. To reduce interference between decision levels during training, we adopt a staged procedure: experts are first trained through supervised learning on rule-based demonstrations, after which their parameters are frozen and subnet orchestrators are optimized using IPPO. We evaluate the proposed method in the CAGE 4 cyber defense environment. Compared with existing methods, our method converges faster and improves the average return by 54.81 return points over the best-performing baseline, showing better training efficiency and defense performance.

*Özet kaynağı: openalex:W7242376970 — lisans: cc-by. Tam metin incelenmedi.*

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

- DOI: https://doi.org/10.3390/sym18122034
- OpenAlex: https://openalex.org/W7242376970
- Metadata kaynakları: openalex:W7242376970 (toplama: 2026-12-11)
