# Banking AI Assistant (Domain-Specific Fine-Tuned SLM)

An end-to-end AI assistant engineered to provide accurate, context-aware responses to complex banking regulatory queries, specifically focused on RBI circulars and guidelines.

## Project Overview
This project transitions from a traditional RAG-based search architecture to a specialized Small Language Model (SLM) implementation. By fine-tuning the `phi-3-mini-4k-instruct` model on a curated dataset of 92 regulatory documents, this assistant minimizes hallucinations and provides domain-specific answers for financial professionals.

## Technical Highlights
* **Fine-Tuning Architecture:** Implemented Supervised Fine-Tuning (SFT) using the `unsloth` library and QLoRA for efficient parameter-optimized training on consumer-grade/cloud hardware.
* **Optimization:** Achieved a significant reduction in training loss (from 2.23 to 1.23) during the 60-step training cycle.
* **Deployment:** Quantized the model to GGUF format (`q4_k_m`) to enable secure, privacy-first, and high-performance local inference via Ollama.
* **Data Pipeline:** Automated processing of regulatory PDFs into structured JSONL Q&A pairs for model training.

## Tech Stack
* **Language:** Python
* **Training Framework:** Unsloth, TRL, HuggingFace
* **Quantization:** GGUF (via llama.cpp)
* **Inference:** Ollama
[Download the fine-tuned GGUF model here](https://huggingface.co/aarushsoni711/Banking_Assistant_SLM)
## Getting Started
1. **Clone the repository:**
   `git clone https://github.com/YOUR_USERNAME/banking-ai-assistant.git`
2. **Install dependencies:**
   `pip install -r requirements.txt`
3. **Run the Inference:**
   Follow the steps in `/notebooks/Banking_SLM_Training_Public.ipynb` to load your quantized GGUF model into your local Ollama environment.

## Acknowledgments
* Developed during an AI Internship at Think360.ai.
* Special thanks to the team for guidance on architectural scalability and domain-specific LLM deployment.
