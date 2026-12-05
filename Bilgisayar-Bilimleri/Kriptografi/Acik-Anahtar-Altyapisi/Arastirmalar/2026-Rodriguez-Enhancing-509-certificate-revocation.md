---
research_id: doi:10.1016/j.jisa.2026.104728
title: "Enhancing X.509 certificate revocation through Bitcoin UTXO"
authors: ["Ignacio Miguel Rodríguez", "Cristòfol Daudén-Esmel", "Jordi Castellà‐Roca", "Jordi Herrera‐Joancomartí", "Alexandre Viejo"]
year: 2026
published_date: 2026-12-01
updated_date: 2026-12-03
doi: 10.1016/j.jisa.2026.104728
arxiv:
url: https://doi.org/10.1016/j.jisa.2026.104728
publication: "Journal of Information Security and Applications"
publication_type: article
peer_reviewed: true
primary_technology: public-key-infrastructure
related_technologies: []
classification_confidence: high
classification_method: deterministic
keywords: ["X.509 certificates", "certificate revocation", "Bitcoin", "unspent transaction outputs", "blockchain", "public key infrastructure"]
source_ids: ["openalex:W7241978739"]
cited_by_count: 0
content_status: abstract_only
abstract_license: cc-by
retraction_status: none_reported
related_versions: []
collected_at: 2026-12-04
last_checked_at: 2026-12-04
content_verified: false
identifier_verified: crossref
retraction_checked: 2026-12-05
---

# Enhancing X.509 certificate revocation through Bitcoin UTXO

## 1. Araştırmanın özeti

> Certificate revocation is a critical component of the X.509-based Public Key Infrastructure (PKI), yet existing mechanisms such as Certificate Revocation Lists (CRLs) and the Online Certificate Status Protocol (OCSP) present trade-offs in terms of revocation freshness, infrastructure requirements, and privacy. This paper proposes a complementary certificate revocation mechanism based on Bitcoin’s Unspent Transaction Output (UTXO) model in which each X.509 certificate embeds a reference to a dedicated UTXO through a custom non-critical extension, preserving compatibility with existing X.509 workflows. Revocation is represented by spending the associated UTXO, making the revocation state publicly observable and cryptographically verifiable without requiring direct interaction with OCSP-based validation services. The mechanism can optionally grant the certificate holder independent revocation capability while the Certificate Authority (CA) always retains the ability to revoke the certificate. The current design primarily targets bounded PKI deployments rather than Internet-wide deployment across the Web PKI. To assess practical feasibility, UTXO-based validation is implemented in a modified browser environment and evaluated using a local Bitcoin node. The evaluation considers latency, economic cost, aggregate blockchain overhead, and security and privacy implications. Results indicate that within this deployment scope, the mechanism can be integrated with existing PKI workflows while reducing reliance on centralized validation services and providing a deterministic and auditable revocation signal.

*Özet kaynağı: openalex:W7241978739 — lisans: cc-by. Tam metin incelenmedi.*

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
- **Kanonik konum:** [Açık Anahtar Altyapısı](../_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.1016/j.jisa.2026.104728
- OpenAlex: https://openalex.org/W7241978739
- Metadata kaynakları: openalex:W7241978739 (toplama: 2026-12-04)
