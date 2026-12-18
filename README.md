# Mykola · Python AI / LLM Engineer

I'm a computer science student in Poland building language model applications in Python. I work on retrieval-augmented generation (RAG) and test where small models get answers wrong. **Open to internships and junior roles in AI engineering.**

### [Northstar Support](https://github.com/n3wcastlE/northstar-support) · Local support inbox

Northstar retrieves store policies, drafts replies with Qwen3 1.7B and lets a reviewer check the sources before approval. It runs on a laptop with 16 GB of RAM.

I compared **100 drafts across 50 synthetic questions** with and without retrieval. Given the correct category, search ranked the expected policy first in **46 of 50 cases**.

One draft cited the right policy but recommended a board rated for **105 kg** to carry **118 kg**. I added a check that flags conflicting recommendations for a specialist and wrote regression tests for it.

[Experiment](https://github.com/n3wcastlE/northstar-support/blob/main/docs/COMPARISON.md) · [Load check](https://github.com/n3wcastlE/northstar-support/blob/main/app/capacity.py) · [Regression tests](https://github.com/n3wcastlE/northstar-support/blob/main/tests/test_comparison.py)

### [n3wcastle Bot](https://github.com/n3wcastlE/n3wcastle-bot) · Conversation memory

This command-line assistant streams GPT-OSS-20B responses through Groq. Every five successful turns, it summarizes older context while keeping the last four messages intact. It tracks token usage and estimates costs for both replies and summaries.

### Tools I use

`Python` `SQL` `FastAPI` `Pydantic` `SQLite FTS5` `Ollama` `Hugging Face Transformers` `React`
