# Synthetic Dataset Generator


A Google Colab project that generates synthetic datasets with open-source LLMs from Hugging Face, and compares how different models and prompts perform. Built as a project for an LLM engineering course.

## What it does

- Generates structured datasets (product reviews, Q&A pairs, support conversations) as JSON, parsed into a table and exported to CSV
- Compares 3 open models: **Llama 3.1 8B Instruct**, **Phi-4 mini Instruct** and **Qwen 2.5 3B Instruct**
- Tests 3 prompt styles and measures how often each model returns valid JSON
- Provides a **Gradio** web app to choose the model, prompt style, topic, number of rows and temperature, then download the result as a CSV

## How it works

1. Each model's tokenizer applies its own chat template (`apply_chat_template`) to a system prompt and a user prompt
2. The model is loaded in 4-bit with `bitsandbytes`, so even the 8B model fits on a free Colab T4 GPU
3. Only one model is kept in memory at a time and freed before the next one loads
4. The generated text is parsed as JSON and turned into a pandas DataFrame

## Tech stack

Python, Hugging Face Transformers, bitsandbytes (4-bit quantization), Gradio, pandas, Google Colab

## How to run

1. Click the **Open in Colab** badge above
2. Set the runtime to a **T4 GPU** (Runtime, then Change runtime type)
3. Add your Hugging Face token as a Colab secret named `HF_TOKEN` (key icon in the left sidebar)
4. Llama 3.1 is a gated model: accept Meta's terms on its Hugging Face page first, or remove it from the `MODELS` dictionary
5. Run the cells from top to bottom

## Results

*Write your findings here after running the comparison, for example:*

- Which model returned valid JSON most often
- Which model produced the most varied or realistic data
- How the prompt style and temperature changed the results

## Notes

- The generated data is synthetic and may contain errors, so it should not be treated as real data
