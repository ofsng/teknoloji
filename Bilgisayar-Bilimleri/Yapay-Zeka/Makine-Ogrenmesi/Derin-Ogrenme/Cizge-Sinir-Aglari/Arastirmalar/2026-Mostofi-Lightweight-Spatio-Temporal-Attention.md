---
research_id: doi:10.1061/jccee5.cpeng-7864
title: "Lightweight Spatio-Temporal Attention Graph Neural Networks for Construction Investment Valuation: Higher Fidelity than GAT on Large-Scale Data"
authors: ["Fatemeh Mostofi", "Vedat Toğan", "Onur Behzat Tokdemir", "Fethi Kadıoğlu"]
year: 2026
published_date: 2026-11-18
updated_date: 2026-11-21
doi: 10.1061/jccee5.cpeng-7864
arxiv:
url: https://doi.org/10.1061/jccee5.cpeng-7864
publication: "Journal of Computing in Civil Engineering"
publication_type: article
peer_reviewed: true
primary_technology: graph-neural-networks
related_technologies: ["long-short-term-memory", "gated-recurrent-units"]
classification_confidence: high
classification_method: deterministic
keywords: ["spatio-temporal graph neural networks", "gated recurrent unit", "over-smoothing", "investment under uncertainty", "lightweight neural networks", "long short-term memory"]
source_ids: ["openalex:W7235991119"]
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

# Lightweight Spatio-Temporal Attention Graph Neural Networks for Construction Investment Valuation: Higher Fidelity than GAT on Large-Scale Data

## 1. Araştırmanın özeti

> Investment decision-making in construction is influenced by a broad spectrum of uncertainties, encompassing fiscal unpredictability and geopolitical instability. Canonical valuation techniques, grounded in rational expectations, often prove insufficient in accounting for abnormal market behaviors. In response, we propose a lightweight spatio-temporal valuation architecture that incorporates graph neural network (GNN) attention modules and temporal gating operations to evaluate and classify construction projects by ex-ante investment attractiveness as defined by a decision-theoretic proxy: a structured expert-elicited multicriteria score intended to approximate early-stage portfolio screening under uncertainty (i.e., limited information at inception and time-varying macrorisk). This research utilizes a curated corpus of 12,991 global construction initiatives (downsampled from 33,684 records), supplemented with expert-formulated multicriteria rankings and Euler Hermes–derived sovereign risk ratings. Each construction project is encoded as a node within a graph, where connections are established based on regional locality and funding modality, facilitating the modeling of implicit spatial-financial dependencies. The proposed architecture family integrates a lightweight spatio-temporal attention-based graph neural network (STAGNN), which utilizes simple cosine-similarity attention mechanism for dynamic neighborhood weighting, with gated recurrent units (GRUs) to learn the temporal progression of project-level features. We formulate and evaluate multiple hybrid configurations, including different GRU variants, and nongated STAGNN variations and other standard baselines like graph convolutional network (GCN)–recurrent neural network (RNN) and graph attention network (GAT)–long short-term memory (LSTM) models in binary classification tasks (distinguishing very high from premium investment potential). Results show strong performance gains from incorporating STAGNN into spatio-temporal architectures. STAGNN reached 96% accuracy and F1 scores, recording 99% area under the receiver operating characteristic curve (AUC), underscoring the potential of a high-fidelity yet low-complexity model in minimizing false classifications and preserving high model fidelity. STAGNN’s cosine-attention eliminates dense layers and avoids multilayer perceptrons (MLPs) and multiheads, reducing parameter count and architectural complexity. It outperforms the GRU-enhanced AGNN-GAT model in prior study while keeping the design lightweight. Crucially, the attention mechanism alleviated over smoothing, preserving node-level distinctiveness in complex network topologies. The proposed framework enables rapid, data-driven investment flagging, obviating reliance on manual input, thereby advancing portfolio design strategies and risk analytics.

*Özet kaynağı: openalex:W7235991119 — lisans: cc-by. Tam metin incelenmedi.*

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
- **Kanonik konum:** [Çizge Sinir Ağları](../_index.md)
- **İlişkili:** [Uzun Kısa Süreli Bellek](../../Yinelemeli-Sinir-Aglari/Uzun-Kisa-Sureli-Bellek/_index.md), [Kapılı Yinelemeli Birimler](../../Yinelemeli-Sinir-Aglari/Kapili-Yinelemeli-Birimler/_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.1061/jccee5.cpeng-7864
- OpenAlex: https://openalex.org/W7235991119
- Metadata kaynakları: openalex:W7235991119 (toplama: 2026-11-30)
