# Text to First-Order Logic Translator (LogicLLaMA Colab)

A Google Colab notebook that translates plain English text (natural language) into formal **first-order logic (FOL)** rules using the **LogicLLaMA 7B** direct-translation LoRA adapter on top of **Llama 2 7B** (loaded in 8-bit).

## Prerequisites & Setup

1. **Select a GPU Runtime:**
   - Open the notebook in Google Colab.
   - Go to **Runtime > Change runtime type** and choose **T4 GPU** (or another CUDA-capable NVIDIA GPU). CPU-only runtimes are not supported by the notebook's check and will be far too slow for 7B inference.
2. **Request Llama 2 Access on Hugging Face:**
   - Sign in to your Hugging Face account and request access to [`meta-llama/Llama-2-7b-hf`](https://huggingface.co/meta-llama/Llama-2-7b-hf).
   - Wait for approval and ensure you accept the license terms on the model page.
3. **Add Your Hugging Face Token to Colab Secrets:**
   - In Colab, click the **Secrets** icon (key symbol) on the left sidebar.
   - Create a secret named **`LogicLLaMa`** and paste a Hugging Face **Read** token as its value.
   - Toggle **Notebook access** on for `LogicLLaMa` so the notebook can read it.

## How to Use

Run the cells sequentially from top to bottom:

1. **Check GPU & Install Packages:** Verifies CUDA availability and installs `transformers`, `peft`, `accelerate`, `bitsandbytes`, `sentencepiece`, and `huggingface_hub`.
2. **Authenticate:** Logs into Hugging Face using `userdata.get("LogicLLaMa")`.
3. **Load Base Model & Adapter:** Downloads and quantizes `meta-llama/Llama-2-7b-hf` in 8-bit (`BitsAndBytesConfig(load_in_8bit=True)`) to fit comfortably in GPU memory, then attaches `yuan-yang/LogicLLaMA-7b-direct-translate-delta-v0.1` via `PeftModel`. *(Initial download and loading take a few minutes.)*
4. **Translate via Python Function:** Call `traduce_in_fol(text, max_new_tokens=128)` directly in a code cell:
   ```python
   fol_rule = traduce_in_fol("All students who study pass the exam.")
   print(fol_rule)
