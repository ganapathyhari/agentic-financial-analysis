# Agentic Financial Analysis

An AI-powered framework for extracting, processing, and analyzing financial documents from EV companies using Docling and Ray Data at scale.

## 🎯 Project Overview

This project builds an **Agentic Framework for Financial Insights** that combines:
- **Docling**: Advanced document extraction from PDFs and HTML files
- **Ray Data**: Scalable distributed data processing
- **AI Agents**: Intelligent analysis and insight generation (roadmap)

### Current Capabilities

✅ **Document Ingestion**
- Automated discovery of financial documents (PDFs, HTML)
- Parallel document processing with Ray
- Support for UK Companies House filings and US SEC 10-K reports

✅ **Data Processing**
- Distributed extraction using Docling
- Ray Dataset creation for scalable operations
- Filtering, joining, and transformation pipelines
- Metadata enrichment with company information

✅ **Analysis & Export**
- Statistical analysis of document content
- CSV export for downstream processing
- Visualization support (matplotlib)

## 🚀 Quick Start

### Prerequisites

```bash
Python 3.9+
pip or conda
```

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/agentic-financial-analysis.git
cd agentic-financial-analysis

# Install dependencies
pip install -r requirements.txt
```

### Usage

```bash
# Run the document processing notebook
jupyter notebook notebooks/01_document_processing.ipynb
```

## 📁 Project Structure

```
agentic-financial-analysis/
├── src/
│   ├── ingestion/          # Document fetching and discovery
│   ├── processing/         # Docling + Ray processing pipelines
│   ├── agents/             # AI agents for analysis (roadmap)
│   └── utils/              # Helper functions
├── notebooks/
│   └── 01_document_processing.ipynb  # Main processing notebook
├── data/                   # Data directory (gitignored)
├── docs/                   # Documentation
├── tests/                  # Unit tests
├── config/                 # Configuration files
├── examples/               # Example scripts
├── requirements.txt        # Python dependencies
├── .gitignore             # Git ignore rules
├── LICENSE                # MIT License
└── ROADMAP.md             # Project roadmap

```

## 🔧 Features

### Document Processing Pipeline

1. **Discovery**: Automatically scan directories for financial documents
2. **Extraction**: Use Docling to convert PDFs/HTML to structured markdown
3. **Parallel Processing**: Leverage Ray for distributed document conversion
4. **Dataset Creation**: Build Ray Datasets for scalable operations
5. **Enrichment**: Join with company metadata
6. **Analysis**: Generate insights and statistics

### Supported Document Types

- **UK**: Companies House filings (Annual accounts, confirmation statements)
- **US**: SEC 10-K filings (HTML format)

### Companies Tracked

**UK EV Companies:**
- Tevva Motors
- Arrival
- LEVC (London EV Company)

**US EV Companies:**
- Nikola Corporation (NKLA)
- Rivian Automotive (RIVN)

## 📊 Example Output

```python
# Document Discovery Summary
Total documents found: 10
UK filings (PDF): 6
US filings (HTML): 4

# Processing Results
✅ Conversion Complete!
   Successful: 10
   Failed: 0

# Analysis
Documents by Company:
LEVC              2
Tevva Motors      2
Arrival           2
Nikola Corp       2
Rivian Auto       2
```

## 🗺️ Roadmap

See [ROADMAP.md](ROADMAP.md) for detailed development plans.

### Phase 1: Foundation (Current) ✅
- Document ingestion pipeline
- Docling + Ray integration
- Basic data processing

### Phase 2: Intelligence (Q2 2026)
- LLM integration for document understanding
- Financial metrics extraction
- Sentiment analysis

### Phase 3: Agentic Framework (Q3 2026)
- Multi-agent system for analysis
- Automated insight generation
- Interactive query interface

### Phase 4: Production (Q4 2026)
- API development
- Web dashboard
- Real-time monitoring

## 🛠️ Technology Stack

- **Document Processing**: Docling
- **Distributed Computing**: Ray Data
- **Data Analysis**: Pandas, NumPy
- **Visualization**: Matplotlib, Plotly (planned)
- **AI/ML**: LangChain, OpenAI (planned)
- **Storage**: CSV, Parquet (planned)

## 📝 Documentation

- [Installation Guide](docs/installation.md) (coming soon)
- [API Reference](docs/api.md) (coming soon)
- [Contributing Guide](docs/contributing.md) (coming soon)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Docling](https://github.com/DS4SD/docling) - Document understanding framework
- [Ray](https://www.ray.io/) - Distributed computing framework
- EV companies for publicly available financial data

## 📧 Contact

For questions or feedback, please open an issue on GitHub.

---

**Note**: This project is for educational and research purposes. Always verify financial data from official sources.