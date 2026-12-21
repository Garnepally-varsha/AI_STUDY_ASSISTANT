# AI Study Assistant

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Garnepally-varsha/AI_STUDY_ASSISTANT/blob/main/AI_STUDY_ASSISTANT.ipynb)

I built this notebook to make studying and revising a bit faster. Instead of digging through long notes or textbooks before an exam, you can drop in your study material (or a question) and get quick summaries and explanations.

## What it helps with
- Breaking down long notes or topics into short, readable summaries
- Explaining confusing concepts in simpler words
- Generating `[e.g., quick Q&A / practice questions / key points]` for last-minute revision

## How it works
1. You give it your study content or ask a question (`[e.g., paste text, upload a PDF, or type a prompt]`).
2. The notebook cleans up the input and sends it to `[e.g., Gemini / OpenAI / Hugging Face model]`.
3. It prints back a clean response you can actually study from.

## Built with
- **Python** in **Google Colab / Jupyter Notebook**
- **Model:** `[e.g., Gemini API / GPT / whatever model you used]`
- **Libraries:** `[e.g., google-genai, pypdf, etc.]`

## How to run it

**In Google Colab (easiest)**
1. Click the **Open In Colab** badge at the top.
2. Add your API key in Colab **Secrets** (the key icon on the left) or when the cell asks for it.
3. Hit **Runtime → Run all**.

**On your own computer**
```bash
git clone [https://github.com/Garnepally-varsha/AI_STUDY_ASSISTANT.git](https://github.com/Garnepally-varsha/AI_STUDY_ASSISTANT.git)
cd AI_STUDY_ASSISTANT
pip install jupyter [your libraries here]
jupyter notebook AI_STUDY_ASSISTANT.ipynb
