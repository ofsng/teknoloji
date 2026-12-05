---
research_id: doi:10.3991/ijim.v20i22.63732
title: "Dynamic Integration of Heterogeneous Mobile Interaction Data Based on Change Data Capture and Stream Processing"
authors: ["Changhui Zhu", "Shouyu Sun", "Yue Tian", "Yizhang Wang"]
year: 2026
published_date: 2026-11-30
updated_date: 2026-12-02
doi: 10.3991/ijim.v20i22.63732
arxiv:
url: https://doi.org/10.3991/ijim.v20i22.63732
publication: "International Journal of Interactive Mobile Technologies (iJIM)"
publication_type: article
peer_reviewed: true
primary_technology: stream-processing
related_technologies: ["data-integration"]
classification_confidence: high
classification_method: deterministic
keywords: ["heterogeneous data integration", "change data capture", "stream processing", "data freshness", "event representation"]
source_ids: ["openalex:W7241612442"]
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

# Dynamic Integration of Heterogeneous Mobile Interaction Data Based on Change Data Capture and Stream Processing

## 1. Araştırmanın özeti

> The continuous generation and modification of heterogeneous data in mobile interaction systems impose increasing requirements on integration latency, data freshness, and cross-source consistency. Conventional batch-oriented integration introduces synchronization delays, while change data capture (CDC) alone cannot resolve the temporal and semantic differences between database changes and interaction events. This study proposes a dynamic heterogeneous data integration framework that combines incremental CDC with stateful stream processing. Relational changes and mobile interaction records are first transformed into a unified event representation. A temporal-semantic association mechanism then integrates heterogeneous events according to identity correspondence, temporal proximity, and semantic compatibility. A workload-adaptive strategy further regulates stream processing using the event arrival rate, queue backlog, and processing delay. Controlled replay experiments were constructed from public mobility records and evaluated against batch ETL, CDC-only integration, and fixed-window stream processing. Under the principal workload of 20,000 events/s, the proposed framework achieved a P95 integration latency of 132 ms, a freshness lag of 94 ms, and an integration consistency of 99.1%. Compared with fixed-window stream processing, P95 latency and freshness lag were reduced by 21.0% and 26.6%, respectively. At 30,000 events/s, the latency reduction reached 39.2%, indicating greater robustness as processing backlog increased. Ablation results further showed that temporal-semantic association primarily improved cross-source matching accuracy, whereas workload adaptation mainly limited latency growth under sustained traffic. The proposed framework provides a structured approach to integrating continuously changing operational and interaction data under dynamic mobile workloads.

*Özet kaynağı: openalex:W7241612442 — lisans: cc-by. Tam metin incelenmedi.*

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
- **Kanonik konum:** [Akış İşleme](../_index.md)
- **İlişkili:** [Veri Entegrasyonu](../../../../Veritabanlari-ve-Bilgi-Sistemleri/Veri-Entegrasyonu/_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.3991/ijim.v20i22.63732
- OpenAlex: https://openalex.org/W7241612442
- Metadata kaynakları: openalex:W7241612442 (toplama: 2026-12-04)
