---
research_id: doi:10.1111/cgf.70642
title: "Neural Toroidal Patch: On Smooth Meshes, the Presence of a Local Analytic Base Matters More Than Its Form or the Network Architecture"
authors: ["Jinyoung Choi", "Youngjin Park"]
year: 2026
published_date: 2026-11-13
updated_date: 2026-12-09
doi: 10.1111/cgf.70642
arxiv:
url: https://doi.org/10.1111/cgf.70642
publication: "Computer Graphics Forum"
publication_type: article
peer_reviewed: true
primary_technology: network-architecture
related_technologies: []
classification_confidence: high
classification_method: deterministic
keywords: ["network architecture", "data efficiency", "principal curvatures"]
source_ids: ["openalex:W7226006484"]
cited_by_count: 0
content_status: abstract_only
abstract_license: cc-by
retraction_status: none_reported
related_versions: []
collected_at: 2026-12-14
last_checked_at: 2026-12-14
content_verified: false
identifier_verified: crossref
retraction_checked: 2026-12-16
---

# Neural Toroidal Patch: On Smooth Meshes, the Presence of a Local Analytic Base Matters More Than Its Form or the Network Architecture

## 1. Araştırmanın özeti

> In neural surface representation, how much does the presence of a geometric prior matter relative to its specific form or the network architecture? We study this question using the Neural Toroidal Patch (NTP), a representation built on the osculating torus, a local approximant that makes second‐order contact with the target surface by matching position, normal, and both principal curvatures at each seed vertex. NTP decomposes a triangle mesh into toroidal patches by curvature‐based fitting and iterative refinement; an MLP is then trained to predict only a small scalar residual along the torus normal, with the torus itself accounting for most of the local geometry. Holding the patch decomposition fixed and the training protocol uniform, no tested architectural augmentation improves over a flat three‐layer MLP with 41K parameters, and a hierarchical design with 3.7× more parameters performs no better, scoring slightly but consistently lower across all five random seeds. An osculating torus, an osculating paraboloid, and a tangent plane reach comparable accuracy, within about 1.2 × at supervised vertices and roughly 2× when the surface is queried continuously between vertices, so the specific form of the analytic base contributes less to final accuracy than its presence. In contrast, removing the base entirely, using a capacity‐matched Direct MLP, is an order of magnitude worse; a control that keeps the analytic per‐patch pose but removes the curved base surface remains substantially worse. The base also behaves as a data‐efficient regularizer, its advantage over a base‐free network widening as supervision thins and persisting when the base parameters are fit on the training vertices alone. The learned residual also transfers across shapes. A shared MLP trained on eight meshes adapts to four held‐out meshes by tuning only per‐patch latent codes, roughly halving their error, whereas a randomly initialized frozen baseline barely improves. For the smooth meshes studied here, the presence of an analytic base matters more than its specific form or the network architecture.

*Özet kaynağı: openalex:W7226006484 — lisans: cc-by. Tam metin incelenmedi.*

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
- **Kanonik konum:** [Ağ Mimarisi](../_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.1111/cgf.70642
- OpenAlex: https://openalex.org/W7226006484
- Metadata kaynakları: openalex:W7226006484 (toplama: 2026-12-14)
