# Catalogue index

Use this page as the entry point to the repository's dataset records. The CSVs group records by data type or research use because many datasets support more than one clinical specialty. Use the [specialty map](specialties.md) to find records across catalogues.

## Catalogues

| Catalogue | Records | Main contents | File |
|---|---:|---|---|
| Dental imaging | 22 | Panoramic and periapical radiographs, CBCT, annotations, and segmentation | [dental_imaging.csv](dental_imaging.csv) |
| Oral medicine | 25 | Oral mucosal disease, oral pathology, and oral cancer resources | [oral_medicine.csv](oral_medicine.csv) |
| Digital dentistry | 13 | Intraoral scans, virtual-patient data, facial motion, and jaw tracking | [digital_dentistry.csv](digital_dentistry.csv) |
| Clinical reasoning benchmarks | 6 | Dental QA, multimodal benchmarks, and controlled-access clinical sets | [clinical_reasoning_benchmarks.csv](clinical_reasoning_benchmarks.csv) |

The 66 rows are catalogue records, not necessarily 66 unique datasets. Check identifiers, source URLs, and verification notes before counting or combining records.

## Find records

- **By specialty:** open the [specialty map](specialties.md), which links to every relevant catalogue and calls out known coverage gaps.
- **By data type or research use:** choose a catalogue from the table above.
- **By access, licence, or verification status:** inspect the corresponding CSV columns and read the [schema guide](SCHEMA.md).

## Dedicated periodontics catalogue

The separately maintained [periodontics-datasets repository](https://github.com/dr-lamia/periodontics-datasets) contains **39 records** spanning photographs, radiographs, ultrasound, longitudinal outcomes, transcriptomics and microbiome. These are **not** included in the 66-row general catalogue total. The SPT PhysioNet record is deliberately cross-linked here in the clinical decision-support CSV; it represents the **same 883-patient cohort**, not an additional independent cohort. The dedicated catalogue now also includes [therapy-resistant periodontitis multi-omics (Zenodo v2)](https://zenodo.org/records/21648577), with 58.1 MB of public-listed gene-expression, metabolite, ELISA and qPCR files. Licence and donor identifiers remain unverified. This record is **not counted** in the 66 general catalogue rows, pending a dedicated Atlas category. Other periodontics-specific omics records likewise remain in the dedicated catalogue.

## Discovery queue

[Open the discovery queue](discovery_queue.csv) for 71 **unverified leads**, not confirmed records: 42 from the [ITU/WHO dental dataset index](https://github.com/sergiouribe/dental_datasets_itu/blob/main/AI_Dental_Datasets_List.md) and 29 from oral-health, population, phenotype, multi-omic, and imaging source lists curated by the [NIDCR Data-Driven Science Hub](https://www.ddshub.nih.gov/data-sources). The queue preserves reported platform, DOI, modality, and scale where listed; each lead needs a primary-source, access, licence, and duplicate check before promotion.

## Curation notes

- These files contain metadata and links, not copies of patient data.
- An empty dataset URL or an unclear access status means direct access was not verified.
- A live link check does not confirm that files remain available or that reuse is permitted.
- See [sources and verification rules](../SOURCES.md) before relying on a record.
