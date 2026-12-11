---
research_id: doi:10.24072/pcjournal.836
title: "HiCDOC: chromatin compartment prediction and differential analysis from Hi-C data with replicates"
authors: ["Élise Maigné", "Cyril Kurylo", "Matthias Zytnicki", "Sylvain Foissac"]
year: 2026
published_date: 2026-11-16
updated_date: 2026-11-26
doi: 10.24072/pcjournal.836
arxiv:
url: https://doi.org/10.24072/pcjournal.836
publication: "Peer Community Journal"
publication_type: article
peer_reviewed: true
primary_technology: chromatin-structure
related_technologies: []
classification_confidence: high
classification_method: deterministic
keywords: ["Hi-C", "chromatin compartments", "3D genome organization", "constrained k-means clustering", "Bioconductor package"]
source_ids: ["openalex:W7234422412"]
cited_by_count: 0
content_status: abstract_only
abstract_license: cc-by
retraction_status: none_reported
related_versions: [{"relation": "preprint", "doi": "hal-05470060", "source": "crossref"}]
collected_at: 2026-12-10
last_checked_at: 2026-12-10
content_verified: false
identifier_verified: crossref
retraction_checked: 2026-12-11
---

# HiCDOC: chromatin compartment prediction and differential analysis from Hi-C data with replicates

## 1. Araştırmanın özeti

> Motivation: The spatial organization in the animal genome plays an essential role in regulating cellular functions, with A/B chromatin compartments reflecting broad differences in transcriptional and epigenetic activity. Hi-C enables genome-wide identification of such compartments, but robust differential analysis between groups of samples remains challenging. Existing approaches largely rely on Principal Component Analysis, which, applied on Hi-C matrices separately, requires heuristic sign choices to merge results and does not naturally incorporate replicates. Results: Here we present HiCDOC, a Bioconductor package for the prediction and differential analysis of chromatin compartments from Hi-C data with replicates. HiCDOC uses constrained k -means clustering to jointly analyze multiple Hi-C matrices, incorporating replicate information to enhance robustness, and provides empirical statistical support for predicted compartment switches. Applied to Hi-C datasets from human tissues and mouse cell lines, HiCDOC identified biologically relevant compartment changes supported by transcriptional differences. Comparisons with existing tools showed both overlap and complementarity, while a controlled benchmark with artificially introduced changes confirmed high sensitivity. Although extensively tested on pairwise comparisons, HiCDOC offers a flexible framework compatible with more complex designs and, in principle, with more than two compartment states. By combining replicate-aware clustering, automatic A/B assignment across chromosomes, extensive quality control, and statistical evaluation, HiCDOC provides an alternative and complementary approach to PCA-based methods for compartment analysis. HiCDOC thus expands the methodological toolkit for exploring 3D genome dynamics and its role in cellular processes. Availability: HiCDOC is implemented in R and C++, and is available on Bioconductor: https://bioconductor.org/packages/release/bioc/html/HiCDOC.html

*Özet kaynağı: openalex:W7234422412 — lisans: cc-by. Tam metin incelenmedi.*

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
- **Kanonik konum:** [Kromatin Yapısı](../_index.md)
<!-- AUTO:TECH:END -->

## 8. İlişkili araştırmalar

_Henüz doldurulmadı. Yalnızca doğrulanabilir kaynaklara dayanan bilgi ekleyin._

## 9. Kaynaklar

- DOI: https://doi.org/10.24072/pcjournal.836
- OpenAlex: https://openalex.org/W7234422412
- Metadata kaynakları: openalex:W7234422412 (toplama: 2026-12-10)
