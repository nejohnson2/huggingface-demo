# Hugging Face Workshop

A 1-hour introduction to working with AI models from the [Hugging Face Hub](https://huggingface.co/models), aimed at undergraduate students with basic Python familiarity.

## Workshop outline (~60 minutes)

| # | Notebook | Topic | Time |
|---|----------|-------|------|
| 1 | [`01_pipeline_intro.ipynb`](notebooks/01_pipeline_intro.ipynb) | The `pipeline()` API: sentiment, generation, summarization | ~15 min |
| 2 | [`02_under_the_hood.ipynb`](notebooks/02_under_the_hood.ipynb) | Tokenizers, models, and logits | ~15 min |
| 3 | [`03_controlling_generation.ipynb`](notebooks/03_controlling_generation.ipynb) | Temperature, top-k, and sampling | ~15 min |
| 4 | [`04_clip_multimodal.ipynb`](notebooks/04_clip_multimodal.ipynb) | CLIP: matching images and text | ~15 min |

## How to run

The notebooks are designed for **Google Colab** (free GPU, no setup):

1. Open Colab: <https://colab.research.google.com/>
2. File → Upload notebook → choose one of the `.ipynb` files in `notebooks/`
3. Runtime → Change runtime type → **T4 GPU** (optional but faster)
4. Run cells top-to-bottom with `Shift+Enter`

Alternatively, run locally with Python 3.11+:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

## Prerequisites

- Basic Python: variables, functions, lists, dictionaries
- A free [Hugging Face account](https://huggingface.co/join) (optional but recommended for downloading models without rate limits)

## What you'll learn

- What the Hugging Face Hub is and how to find models
- The high-level `pipeline()` API for one-line inference
- What's actually happening underneath: tokenization, model forward pass, decoding logits
- How to control text generation with sampling parameters
- How a multimodal model (CLIP) connects images and text in a shared embedding space

## Stretch goals (if time permits)

Each notebook ends with "Try it yourself" prompts students can extend.
