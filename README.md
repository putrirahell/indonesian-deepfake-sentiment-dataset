
# Indonesian Deepfake Sentiment Dataset

## Research Overview

This dataset was collected as part of an undergraduate thesis entitled **"AI-Generated Deepfake Abuse Against Women: Benchmarking Text Classification Models for Public Sentiment Mapping."**

The research compares the performance of Support Vector Machine (SVM) and IndoBERT in sentiment classification and examines the distribution of public sentiment regarding AI-generated deepfake abuse against women.

## Dataset Information

| Attribute | Description |
|---|---|
| Data Source | X (formerly Twitter) |
| Data Collection Method | Web Scraping |
| Data Period | January 2020 – August 2026 |
| Target Language | Indonesian |
| Total Raw Data | 3,416 posts |
| Total Final Data | 2,037 posts |
| File Format | CSV |

## Dataset Structure

The `dataset_mentah_anonim.csv` file contains two columns:

| Column | Description |
|---|---|
| Keyword_Pencarian | Search keyword used during data collection |
| Tweet_Mentah | Raw post text with anonymized user mentions |

## Data Processing

This repository contains the raw dataset collected before manual data selection, data filtering, text preprocessing, and sentiment labeling.

As a raw dataset, it may contain irrelevant posts, noise, and content outside the research scope. Subsequent data selection and filtering resulted in 2,037 posts used in the research.

## Data Anonymization

User mentions in the form of @username have been replaced with the `[USERNAME]` placeholder to reduce the exposure of user identities.

This process preserves the number of records and dataset structure without performing sentiment labeling or other text preprocessing.

## Ethical Considerations

This dataset was collected for academic research purposes. Given the sensitive nature of the research topic, users are expected to respect individual privacy and comply with applicable data protection regulations and platform policies.

The anonymization process is limited to user mentions and does not guarantee complete removal of personally identifiable information.

The original posts remain subject to their respective rights and applicable content redistribution policies.
