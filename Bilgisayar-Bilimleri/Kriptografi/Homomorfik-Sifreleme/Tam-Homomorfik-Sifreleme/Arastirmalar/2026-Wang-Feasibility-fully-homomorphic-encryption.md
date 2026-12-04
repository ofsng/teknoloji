---
research_id: doi:10.3389/fdgth.2026.2006070
title: "Feasibility of fully homomorphic encryption in mental health risk detection via text messages"
authors: ["Jack Wang", "Changyong Feng"]
year: 2026
published_date: 2026-11-25
updated_date: 2026-11-28
doi: 10.3389/fdgth.2026.2006070
arxiv:
url: https://doi.org/10.3389/fdgth.2026.2006070
publication: "Frontiers in Digital Health"
publication_type: article
peer_reviewed: true
primary_technology: fully-homomorphic-encryption
related_technologies: ["privacy-preserving-machine-learning"]
classification_confidence: high
classification_method: deterministic
keywords: ["fully homomorphic encryption", "CKKS scheme", "privacy-preserving machine learning", "cyberbullying detection", "text message analysis", "Taylor polynomial approximation", "text embeddings", "MiniLM", "logistic regression", "zero-knowledge proofs"]
source_ids: ["openalex:W7239812652"]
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

# Feasibility of fully homomorphic encryption in mental health risk detection via text messages

## 1. Araştırmanın özeti

> Cyberbullying detection and online mental health assessments raise significant privacy concerns, requiring strict confidentiality for sensitive textual narratives. Fully Homomorphic Encryption (FHE) enables privacy-preserving machine learning inference on cloud servers, but non-linear activation functions such as the logistic sigmoid require polynomial approximations under schemes like Cheon-Kim-Kim-Song (CKKS). This paper evaluates an encrypted inference pipeline using 384-dimensional text embeddings extracted via all-MiniLM-L6-v2 and logistic regression models for risk classification across a three-party architecture (user, server, clinician). We compare 3rd-degree (f 3) and 5th-degree (f 5) Taylor polynomial activations under CKKS contexts with polynomial degree N = 16,384. Empirical evaluations show that while f 5 improves global accuracy (RMSE = 0.0190 vs. 0.0283), f 3 reduces homomorphic evaluation latency by 36.2% (1.55 s vs. 2.43 s per 5-sentence block). Across N = 210 targeted near-boundary test samples (p ∈ [0.4, 0.6]), neither approximation induced a single classification swap across the 0.5 threshold (MAE ≤ 0.0099). Additionally, we introduce a theoretical non-interactive zero-knowledge proof framework based on Fiat–Shamir with aborts to defend against Byzantine servers. Our findings demonstrate that 3rd-degree polynomial approximations offer an advantageous trade-off between computational efficiency and inference fidelity in human-in-the-loop clinical risk scoring.

*Özet kaynağı: openalex:W7239812652 — lisans: cc-by. Tam metin incelenmedi.*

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
- **Kanonik konum:** [Tam Homomorfik Şifreleme](../_index.md)
- **İlişkili:** [Gizlilik Korumalı Makine Öğrenmesi](../../../../Yapay-Zeka/Guvenilir-Yapay-Zeka/Gizlilik-Korumali-Makine-Ogrenmesi/_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.3389/fdgth.2026.2006070
- OpenAlex: https://openalex.org/W7239812652
- Metadata kaynakları: openalex:W7239812652 (toplama: 2026-11-30)
