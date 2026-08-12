# How AI Works: From Machine Learning to Large Language Models

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BoyAomGame/ai_notebook/blob/main/how_ai_works.ipynb)
[![เปิดฉบับภาษาไทยใน Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BoyAomGame/ai_notebook/blob/main/how_ai_works_th.ipynb)

An executable, intuition-first course explaining how machine learning grows from simple linear models into neural networks, computer vision systems, transformers, and large language models.

Each language edition is contained in one Jupyter notebook and is intended for readers who already know basic Python. It uses real public datasets downloaded from their internet sources; no API key, paid service, or generated training dataset is required.

## Notebook languages

| Language | Notebook |
|---|---|
| English | [`how_ai_works.ipynb`](how_ai_works.ipynb) |
| ภาษาไทย | [`how_ai_works_th.ipynb`](how_ai_works_th.ipynb) |

The Thai edition translates all lessons and code comments while preserving the executable Python code from the English edition.

## Start learning

The easiest option is to click the Google Colab badge for your preferred language, then select:

1. **Runtime > Change runtime type**
2. Choose a **T4 GPU** when available
3. Select **Runtime > Run all**

You can also download and open [`how_ai_works.ipynb`](how_ai_works.ipynb) in JupyterLab or another compatible notebook environment.

## What the notebook covers

### 1. Foundations

- AI, machine learning, deep learning, and generative AI
- Features, labels, parameters, inference, loss, and gradients
- Training, validation, testing, baselines, and generalization
- The minimum vector, matrix, probability, and derivative intuition

### 2. Classical machine learning

- Linear regression implemented with NumPy
- Binary logistic regression implemented with NumPy
- k-nearest neighbors, logistic regression, decision trees, random forests, and SVMs
- Decision boundaries, confusion matrices, learning curves, overfitting, and data leakage
- PCA and k-means clustering

### 3. Neural networks and computer vision

- Neurons, activation functions, cross-entropy, and backpropagation
- A two-layer neural network implemented with NumPy
- PyTorch tensors and automatic differentiation
- Dense neural network and convolutional neural network comparison
- Error analysis and visualization of learned convolution filters

### 4. Language models and transformers

- Character and subword tokenization
- Embeddings, next-token prediction, cross-entropy, and perplexity
- Bigram and GRU language models
- Masked self-attention calculated step by step
- A decoder-only mini-GPT built and trained from its individual components
- Temperature, top-k, and top-p text generation

### 5. Modern LLM systems

- Tokenization and generation with pretrained GPT-2
- Pretraining, instruction tuning, RLHF, and DPO
- Retrieval-augmented generation, tools, and agents
- KV caching, quantization, evaluation, hallucination, bias, and safety
- How the notebook models differ from production-scale systems

## Runtime profiles

The notebook begins with one editable configuration cell:

```python
PROFILE = "auto"  # "auto", "quick", or "full"
SEED = 42
```

| Profile | Intended environment | Behavior |
|---|---|---|
| `auto` | Any | Selects `full` on a CUDA GPU and `quick` on CPU |
| `quick` | CPU or short lesson | Uses smaller image subsets and compact training schedules |
| `full` | Colab GPU | Uses the complete Fashion-MNIST dataset and trains larger models longer |

Training times vary with the Colab hardware assigned to the session. The full profile is intentionally more substantial and is not recommended for an ordinary CPU.

## Public data and models

The notebook downloads and caches these resources when their sections run:

| Resource | Used for | Source and license |
|---|---|---|
| Iris | Classical supervised and unsupervised learning | [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/53/iris), CC BY 4.0 |
| Fashion-MNIST | Dense networks and CNNs | [Zalando Research](https://github.com/zalandoresearch/fashion-mnist), MIT |
| Tiny Shakespeare | Sequence models and mini-GPT | [Karpathy's char-rnn repository](https://github.com/karpathy/char-rnn/tree/master/data/tinyshakespeare) |
| GPT-2 small | Pretrained-model inspection and generation | [Hugging Face model card](https://huggingface.co/openai-community/gpt2), MIT |

Fashion-MNIST downloads are checked against the MD5 values published by its maintainers. Downloads are cached in `DATA_DIR`, retried after transient failures, and use fallback sources where available.

## Local use

Google Colab is the supported default because it provides the required Python environment and optional GPU. For local use, install Python 3.10 or newer and launch the notebook with JupyterLab. The setup cell installs packages that are missing from the active notebook environment.

The main libraries are:

- NumPy and pandas
- Matplotlib and seaborn
- scikit-learn
- PyTorch
- Hugging Face Transformers

The pretrained GPT-2 section downloads approximately 500 MB of model files. It does not require a Hugging Face account or authentication token.

## Reproducibility and evaluation

- Random generators use `SEED = 42` by default.
- Data splitting is deterministic and stratified where appropriate.
- Preprocessing statistics are learned from training data only.
- Fashion-MNIST uses separate training, validation, and final test data.
- Language models are evaluated with held-out cross-entropy and perplexity.
- Notebook cells have no stored outputs, so results come from the reader's current run rather than hidden state.

Some GPU operations can still vary slightly across hardware and library versions despite fixed seeds.

## Scope and limitations

This is a learning resource, not a production AI system. Its executable path focuses on machine learning through language models. Symbolic reasoning, reinforcement learning, robotics, diffusion models, and multimodal AI are positioned conceptually but are not implemented as full projects.

The generated text examples can be incorrect, biased, or inappropriate. Do not treat language-model output as verified information or use these demonstration models for consequential decisions.

## References

The notebook includes dataset attribution, licenses, foundational papers, official documentation, a final glossary, and exercises for extending each major section.

## License

No repository-level license has been declared. The downloaded datasets and pretrained model remain subject to the licenses and terms published by their respective maintainers.
