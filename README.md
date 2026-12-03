# RAG From Scratch — No LangChain

Built a complete Retrieval-Augmented Generation (RAG) system from scratch in Python, without using LangChain or any RAG framework.

Most tutorials hide the logic behind frameworks. This project shows every step clearly: Chunk → Embed → Retrieve → Augment → Generate.

## How It Works

1. **Chunk:** Split PDF text into small chunks
2. **Embed:** Convert chunks + question into vectors using `sentence-transformers` (all-MiniLM-L6-v2)
3. **Retrieve:** Find best chunk using Cosine Similarity
4. **Augment:** Build prompt as `Context: {best_chunk} + Question: {question}`
5. **Generate:** Send prompt to Groq LLM, get 1-sentence answer

## Key Learning: No Hallucination

Tested with a question NOT in the document:

**Q:** What is the CEO's salary?
**A:** "I'm sorry, but I don't have that information."

Because the prompt says `Answer using ONLY the context`, the model does not make up answers.

## Example

**Q:** When is Project Nebula launching?
**A:** Project Nebula is launching on November 14, 2026.

**Q:** How many remote days are allowed per week?
**A:** Employees are allowed up to 3 remote days per week (Tuesday mandatory in-office).

## Tech Stack
- Python
- sentence-transformers
- scikit-learn (cosine_similarity)
- Groq API (Llama model)
- python-dotenv for API keys

## How To Run

1. Clone repo
2. Create `.env` file: `GROQ_API_KEY=your_key_here`
3. Install: `pip install -r requirements.txt`
4. Run notebook `rag-from-scratch.ipynb`
5. Change `question` variable and ask anything

## What I Learned
- Augment is just pasting the chunk inside the prompt — no magic
- `f"""..."""` is how we inject context + question into prompt
- Good RAG says "I don't know" when answer is not in doc
- Groq gives super fast inference for RAG
