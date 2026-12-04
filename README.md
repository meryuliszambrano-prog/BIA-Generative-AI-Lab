# Lesson 13 Lab – Generative AI Essentials

**Text Generation and Prompt Engineering with GPT-2**

Student: Meryulis Zambrano | Diploma in Business Intelligence Analyst (BIA) – Willis College
Course: Introduction to AI – Lesson 13 (Generative AI Essentials)

---

## Project Description

This lab introduces the basics of **generative AI** and **prompt engineering** using **GPT-2**, an open pre-trained language model from Hugging Face `transformers`.
The notebook shows how a language model generates text one token at a time and how different parameters and prompts change the result.

## Tasks Covered

1. **Set up the environment:** install `transformers` and `torch` and import the required modules
2. **Load the pre-trained model and tokenizer:** `GPT2LMHeadModel` and `GPT2Tokenizer` (`gpt2`)
3. **Define a text generation function:** `generate_text()` encodes the prompt, generates text and decodes the output
4. **Experiment with prompts and parameters:**
   - Exercise 1: basic text generation
   - Exercise 2: controlling output length (`max_length` 50 vs 200)
   - Exercise 3: adjusting temperature (0.2 vs 1.5)
   - Exercise 4: using `top_k` and `top_p`
   - Exercise 5: prompt engineering with a base prompt and a list of topics
   - Bonus: interactive prompt engineering with user input
5. **More examples:** chat-like interaction (`ask_gpt2`), multi-turn conversation (`chat_with_gpt`), blog post, email generator, article summary and code explanation

## Improvements Beyond the Lab

- Passed the `attention_mask` and `pad_token_id` to remove the generation warnings
- Fixed a bug in `chat_with_gpt()` (it called `ask_gpt2()` without `tokenizer` and `model`) and added conversation history
- Added `set_seed(42)` so the results can be reproduced
- Improved `ask_gpt2()`: it decodes only the new tokens and stops when the model invents the next "User:" turn
- Added an example that reduces repetition with `repetition_penalty` and `no_repeat_ngram_size`
- Added a bar chart that shows how temperature changes the probabilities of the next token
- Added observations about hallucinations and the limits of a base model, plus a conclusions table

## Key Findings

| Parameter | Low value | High value |
|---|---|---|
| `max_length` | short text | long text |
| `temperature` | predictable, repetitive | creative, less coherent |
| `top_k` / `top_p` | focused | varied |

- GPT-2 is a small base model (124M parameters, 2019). It continues text but does not follow instructions, so the outputs for instruction-style prompts are often off-topic.
- For GPT-2, starting the text you want works better than giving an instruction.
- Generated text can sound confident and still be false (hallucination), so AI output must always be checked.

## Repository Contents

| File | Description |
|---|---|
| `Lesson_13_Lab_Generative_AI.ipynb` | Colab notebook with code, comments and outputs |
| `Lesson_13_Lab_Generative_AI.pdf` | PDF copy of the notebook with outputs |
| `README.md` | Project description and instructions |

## How to Run

1. Open `Lesson_13_Lab_Generative_AI.ipynb` in **Google Colab** (or Jupyter).
2. Select **Runtime → Run all**. The first run downloads the GPT-2 model (about 550 MB).
3. In the Bonus Exercise, type a prompt in the input box and press **Enter**.
4. To try the multi-turn chat, uncomment `chat_with_gpt()` and type `exit` to finish.

## Technologies

Python · Google Colab · PyTorch · Hugging Face Transformers · GPT-2 · Matplotlib · Git/GitHub

---

*AI tools (Claude) were used to support code development, code review, visualizations and report writing.*
