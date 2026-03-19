---
name: geo-dataset-researcher
description: Automatically discover and collect GEO (Gene Expression Omnibus) datasets for any disease through PubMed literature search and GEO database direct query. Generates structured HTML reports with dataset metadata and can send reports via email. Use when users need to systematically collect public gene expression datasets for bioinformatics research, set up automated dataset monitoring, or discover relevant datasets for a specific disease, or generate dataset inventory for research grants. Keywords: GEO, bioinformatics, dataset discovery, PubMed, NCBI, microarray, RNA-seq, scRNA-seq, automation, email.
license: MIT
compatibility: Requires Python 3.8+ for search script, Python 2.7+/3.x for email sending. Internet connection needed for PubMed/GEO API access. No API keys required - uses free NCBI Entrez API.
metadata:
  version: "1.0.0"
  category: Data & Analytics
  tags:
    - bioinformatics
    - GEO
    - dataset
    - PubMed
    - automation
    - email
    - research
    - NCBI
    - data-collection
---

# GEO Dataset Researcher

## Overview

This skill systematically collects GEO (Gene Expression Omnibus) datasets for any disease through a dual-path search strategy, generates structured HTML reports, and can send reports via email.

## How It Works

### Keyword Strategy

The skill exploits a common pattern in scientific writing: when researchers use GEO datasets, they typically disclose the data source in the Methods section with phrases like:
- "downloaded from GEO"
- "deposited in Gene Expression Omnibus"
- "publicly available dataset"

By searching PubMed with these keywords, we can discover papers that contain GSE accession numbers.

### Two Search Pathways

**Path A: PubMed Literature Search**
1. Search with 10 keyword combinations
2. Extract GSE numbers from abstracts using regex `GSE\d{4,7}`
3. Collect all discovered dataset IDs

**Path B: GEO Direct Query**
1. Query NCBI Entrez API (GDS database)
2. Retrieve GSE accession lists
3. Discover datasets not mentioned in PubMed

## Quick Start

### Prerequisites
- Python 3.8+ (for search functionality)
- Python 2.7+/3.x (for email sending)
- Internet connection

### Basic Usage

```bash
# Search for a disease
py -3 scripts/geo_researcher.py \
  --disease "rheumatoid arthritis" \
  --abbr RA \
  --output "./reports"
```

### With Email Delivery

```bash
# Set SMTP credentials
export GEO_SMTP_USER="your_email@example.com"
export GEO_SMTP_PASS="your_auth_code"

# Run with email
python scripts/daily_run.py
```

## Output

Generates an HTML report containing:
- Search methodology and keywords
- Summary table of all datasets
- Detailed metadata (GSE ID, samples, species, platform, title, abstract)
- Direct GEO download links

## Customization

### Switch Diseases

Edit `scripts/daily_run.py`:

```python
CONFIG = {
    "disease": "your disease name",
    "abbr": "ABBR",
    "email_to": "your@email.com",
}
```

### Add Keywords

Edit `PUBMED_KEYWORD_TEMPLATES` in `scripts/geo_researcher.py`:

```python
PUBMED_KEYWORD_TEMPLATES = [
    "{disease} GEO",
    "{disease} microarray",
    "{disease} RNA-seq",
    # Add your custom keywords here
]
```

## Use Cases

- **Meta-analysis preparation**: Collect datasets before differential expression analysis
- **Literature review**: Discover datasets while surveying papers
- **Monitoring alerts**: Daily/weekly notifications for new datasets
- **Grant preparation**: Demonstrate data availability
- **Lab automation**: Integrate into bioinformatics pipelines

## Error Handling

- Network timeouts: 15-30 second timeouts with automatic retry
- API failures: Graceful degradation with warning messages
- Invalid GSE IDs: Skips malformed entries
- Email failures: Clear troubleshooting guidance
- Chinese filenames: Python 2/3 compatible unicode handling

## File Structure

```
geo-dataset-researcher/
├── SKILL.md              # This file
├── README.md             # Documentation
├── LICENSE               # MIT License
└── scripts/
    ├── geo_researcher.py # Main search (Python 3)
    ├── send_report.py    # Email sending (Python 2/3)
    └── daily_run.py      # Scheduled task entry
```

## Performance

- Search time: 1-3 minutes for 10 keyword queries
- Rate limiting: Built-in 0.3-0.4s delays between API calls
- Max results: Configurable (default: 20 papers/keyword, 100 GEO entries)
