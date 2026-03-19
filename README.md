# GEO Dataset Researcher

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Compatible-blue)](https://agentskills.io)

> Automatically discover and collect GEO (Gene Expression Omnibus) datasets for any disease, generate structured HTML reports, and send via email.

## 🚀 Features

- **Dual-Path Search Strategy**: PubMed literature search + GEO database direct query
- **Intelligent Keyword Discovery**: Leverages scientific writing patterns to find datasets
- **Universal Disease Compatibility**: Works for any disease - just change the name
- **Automated GSE Extraction**: Regex-based GEO accession number extraction
- **Rich Metadata Collection**: Sample counts, species, platforms, abstracts
- **Email Delivery**: Built-in SMTP support (Python 2/3 compatible)
- **Scheduled Automation**: Ready for cron/Task Scheduler integration

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/wuzenan44/geo-dataset-researcher.git

# Navigate to directory
cd geo-dataset-researcher
```

## 🔧 Quick Start

### Basic Search

```bash
py -3 scripts/geo_researcher.git

cd geo-dataset-researcher
```

## 🔧 Quick Start

### Basic Search

```bash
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

# Run
python scripts/daily_run.py
```

## 📖 How It Works

### Keyword Strategy

When researchers use GEO datasets, they typically disclose the data source in Methods section:
- "downloaded from GEO"
- "deposited in Gene Expression Omnibus"
- "publicly available dataset"

By searching PubMed with these keywords, we discover papers containing GSE accession numbers.

### Search Pathways

| Path | Description |
|------|-------------|
| **PubMed Search** | Extract GSE IDs from paper abstracts |
| **GEO Direct Query** | Query NCBI Entrez API for additional datasets |

## 📊 Output

Generates HTML report with:
- Search methodology and keywords
- Summary table of datasets
- Detailed metadata (GSE ID, samples, species, platform, title)
- Direct GEO download links

## ⚙️ Configuration

### Switch Diseases

Edit `scripts/daily_run.py`:

```python
CONFIG = {
    "disease": "alzheimer disease",
    "abbr": "AD",
    "email_to": "your@email.com",
}
```

### Email Setup (QQ Mail Example)

1. Login to mail.qq.com → Settings → Account
2. Enable "POP3/SMTP Service"
3. Get authorization code (NOT login password)
4. Set `GEO_SMTP_USER` and `GEO_SMTP_PASS`

## 📁 File Structure

```
geo-dataset-researcher/
├── SKILL.md              # Agent Skill definition
├── README.md             # This file
├── LICENSE               # MIT License
└── scripts/
    ├── geo_researcher.py # Main search (Python 3)
    ├── send_report.py    # Email sending (Python 2/3)
    └── daily_run.py      # Scheduled task entry
```

## 🎯 Use Cases

- Bioinformatics meta-analysis preparation
- Literature review support
- Dataset monitoring & alerts
- Research grant preparation
- Lab automation pipelines

## 🔑 Requirements

- Python 3.8+ (search functionality)
- Python 2.7+/3.x (email sending)
- Internet connection
- **No API keys required** - uses free NCBI Entrez API

## 📝 License

MIT License - see [LICENSE](LICENSE) file.

## 🙏 Acknowledgments

- [NCBI GEO Database](https://www.ncbi.nlm.nih.gov/geo/)
- [PubMed API](https://www.ncbi.nlm.nih.gov/pmc/tools/oai/)
- [Agent Skills](https://agentskills.io)

---

**Keywords**: GEO, Gene Expression Omnibus, bioinformatics, dataset discovery, PubMed, NCBI, agent skill, automation, microarray, RNA-seq, scRNA-seq
