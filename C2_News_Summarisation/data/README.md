# Task C2 Dataset — XSum (Extreme Summarisation, BBC News)

- **Source:** Hugging Face Datasets (`EdinburghNLP/xsum`)
- **URL:** https://huggingface.co/datasets/EdinburghNLP/xsum
- **Full Size:** 226,711 BBC articles with one-sentence summaries (204,045 train / 11,332 validation / 11,334 test)
- **Subset Used:** 20,000 train / 1,000 validation / 1,000 test articles (sampled with fixed seed `42`)
- **Licence:** MIT / Research use (BBC news articles)

## How to Load

No manual download is required. The notebook loads the dataset directly via Hugging Face `datasets`:

```python
from datasets import load_dataset
xsum = load_dataset("EdinburghNLP/xsum")
```

*(Cached dataset files and model checkpoints > 50 MB are excluded by `.gitignore` and must not be committed to GitHub.)*
