# Setup Guide

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/agentic-financial-analysis.git
cd agentic-financial-analysis
```

### 2. Create Virtual Environment

```bash
# Using venv
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Or using conda
conda create -n financial-analysis python=3.11
conda activate financial-analysis
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Verify Installation

```bash
python -c "import docling; import ray; print('✓ Installation successful')"
```

### 5. Run the Notebook

```bash
jupyter notebook notebooks/01_document_processing.ipynb
```

## Configuration

### Data Directory Structure

Place your documents in the following structure:

```
data/
├── uk_filings/
│   ├── company1/
│   │   └── document.pdf
│   └── company2/
│       └── document.pdf
└── us_filings/
    └── 10k/
        └── ticker-date.html
```

### Update Paths in Notebook

Edit Cell 3 in the notebook to point to your data directory:

```python
BASE_DIR = Path("/path/to/your/data")
OUTPUT_DIR = Path("/path/to/output")
```

## Troubleshooting

### Ray Dashboard Not Accessible

If you can't access the Ray dashboard, check:
```python
import ray
ray.init()
print(ray.get_dashboard_url())
```

### Docling Installation Issues

On macOS, you may need:
```bash
brew install libmagic
```

### Memory Issues

For large documents, increase Ray memory:
```python
ray.init(object_store_memory=2 * 1024 * 1024 * 1024)  # 2GB
```

## Next Steps

1. Review the [README.md](README.md) for project overview
2. Check the [ROADMAP.md](ROADMAP.md) for future plans
3. See [CONTRIBUTING.md](CONTRIBUTING.md) to contribute

## Support

- GitHub Issues: Report bugs
- GitHub Discussions: Ask questions
- Documentation: Check `/docs` folder (coming soon)