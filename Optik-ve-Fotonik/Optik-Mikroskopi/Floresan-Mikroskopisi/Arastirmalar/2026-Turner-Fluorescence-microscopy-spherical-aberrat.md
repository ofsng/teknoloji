---
research_id: doi:10.1117/1.jbo.31.12.126502
title: "Fluorescence microscopy spherical aberration correction with machine learning models trained on synthetic focus-diverse datasets"
authors: ["Sean W Turner", "Scott A Bender", "Charles A DiMarzio"]
year: 2026
published_date: 2026-12-08
updated_date: 2026-12-15
doi: 10.1117/1.jbo.31.12.126502
arxiv:
url: https://doi.org/10.1117/1.jbo.31.12.126502
publication: "Journal of Biomedical Optics"
publication_type: article
peer_reviewed: true
primary_technology: fluorescence-microscopy
related_technologies: ["machine-learning"]
classification_confidence: high
classification_method: deterministic
keywords: ["spherical aberration correction", "fluorescence microscopy", "synthetic image dataset", "U-Net", "diffraction-limited imaging", "microspheres"]
source_ids: ["openalex:W7248777798"]
cited_by_count: 0
content_status: abstract_only
abstract_license: cc-by
retraction_status: none_reported
related_versions: []
collected_at: 2026-12-16
last_checked_at: 2026-12-16
content_verified: false
identifier_verified: crossref
retraction_checked: 2026-12-16
---

# Fluorescence microscopy spherical aberration correction with machine learning models trained on synthetic focus-diverse datasets

## 1. Araştırmanın özeti

> Significance: Aberrations are present in any microscopy system, and are often reduced by careful design and manufacturing at considerable cost. Further aberrations are introduced by exceeding the limits of these corrections, as well as by imprecise manufacturing, and the mismatch of indices of refraction when imaging thick samples. It may be desirable to correct the aberrations caused from low-quality hardware computationally, which allows for lower-cost hardware. Cheaper microscopy could lead to increased diagnostic testing capability where expensive microscopes are unavailable. Aim: We aim to correct hardware-inherent spherical aberrations in microscopy images with phase-diverse image sets which are acquired by introducing known focus diversity. This allows for a trade-off between upfront cost and downstream computation and acquisition time. Introducing phase diversity yields additional spatial information about the object and aberrations, which may be used by a machine learning model for direct image-to-image aberration correction. We focus on spherical aberrations, but aim to target other aberrations in the future. Approach: We generate three synthetic datasets using Fourier optics with incoherent imaging and joint spherical aberration and focus diversity. We train a U-Net style machine learning model for each dataset that takes the set of focus-diverse images as input and predicts the corresponding unaberrated, diffraction-limited image. Results: We show qualitative and quantitative baseline results for fluorescence microscopy spherical aberration correction on three synthetic datasets. We also show that an aberration correction model trained on synthetic microspheres can be used to do aberration correction on real fluorescence microscope images. Our results focus on fluorescence microscopy, but this technique can be applied in any imaging modality where focus diversity provides additional information. Our results achieve better aberration correction than an identical machine learning model trained without focus-diverse images, suggesting that the machine learning models are exploiting additional information in the focus-diverse images. We also show that focus-diverse machine learning may generalize to unseen tasks. Our results indicate that focus diversity adds information that is directly usable in a supervised machine learning context, and provides a method for image-to-image aberration correction. Conclusions: We establish baseline performance for a focus-diverse microscopy aberration correction machine learning model over a variety of metrics on three synthetic datasets. The results show that focus-diverse machine learning for aberration correction is a promising technique and warrants further research to show feasibility in real-world application.

*Özet kaynağı: openalex:W7248777798 — lisans: cc-by. Tam metin incelenmedi.*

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
- **Kanonik konum:** [Floresan Mikroskopisi](../_index.md)
- **İlişkili:** [Makine Öğrenmesi](../../../../Bilgisayar-Bilimleri/Yapay-Zeka/Makine-Ogrenmesi/_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.1117/1.jbo.31.12.126502
- OpenAlex: https://openalex.org/W7248777798
- Metadata kaynakları: openalex:W7248777798 (toplama: 2026-12-16)
