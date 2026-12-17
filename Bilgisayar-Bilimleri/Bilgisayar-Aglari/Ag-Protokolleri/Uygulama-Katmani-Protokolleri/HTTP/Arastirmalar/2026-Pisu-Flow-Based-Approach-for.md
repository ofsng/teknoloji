---
research_id: doi:10.3390/jcp6060226
title: "A Flow-Based Approach for Detecting DoS Attacks in Encrypted QUIC and HTTP/3 Traffic"
authors: ["Lorenzo Pisu", "Diego Soi", "Davide Maiorca", "Giorgio Giacinto", "Marco Martalò"]
year: 2026
published_date: 2026-12-10
updated_date: 2026-12-14
doi: 10.3390/jcp6060226
arxiv:
url: https://doi.org/10.3390/jcp6060226
publication: "Journal of Cybersecurity and Privacy"
publication_type: article
peer_reviewed: true
primary_technology: http
related_technologies: []
classification_confidence: high
classification_method: deterministic
keywords: ["denial-of-service attacks", "QUIC", "HTTP/3", "encrypted traffic", "attack detection", "feature reduction", "cross-dataset generalization"]
source_ids: ["openalex:W7155501060"]
cited_by_count: 0
content_status: abstract_only
abstract_license: cc-by
retraction_status: none_reported
related_versions: []
collected_at: 2026-12-17
last_checked_at: 2026-12-17
content_verified: false
identifier_verified: crossref
---

# A Flow-Based Approach for Detecting DoS Attacks in Encrypted QUIC and HTTP/3 Traffic

## 1. Araştırmanın özeti

> QUIC and HTTP/3 are rapidly becoming core protocols for web communications, and the services that rely on them are exposed to Denial of Service (DoS) attacks. Detecting these attacks is essential, but detectors designed for TCP/TLS traffic do not apply to these UDP-based, encrypted protocols, and few studies have addressed the problem. On a public dataset of these attacks, the original approach classifies individual packets using 46 fields, some of which are only accessible after decryption. Therefore, we propose a flow-based approach that describes each flow with 16 features computed only from packet timing and sizes, without decryption. To the best of our knowledge, this is the first comparison of flow-based and packet-based representations for these attacks under the same conditions. The flow-based representation achieves a significantly higher macro F1-score (76.7% vs. 60.1%), but cannot describe flows with fewer than three packets or constant packet sizes. Reducing the features to 10, which only require two packets, extends this coverage and, retrained on a second public dataset, reaches a macro F1-score of 99% over all its flows. Trained models, however, do not transfer across datasets or to unseen servers.

*Özet kaynağı: openalex:W7155501060 — lisans: cc-by. Tam metin incelenmedi.*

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
- **Kanonik konum:** [HTTP](../_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.3390/jcp6060226
- OpenAlex: https://openalex.org/W7155501060
- Metadata kaynakları: openalex:W7155501060 (toplama: 2026-12-17)
