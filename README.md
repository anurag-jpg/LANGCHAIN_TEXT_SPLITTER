# 🧠 LangChain Text Splitter Examples

This repository demonstrates different **text splitting techniques** using LangChain. These methods are useful for preprocessing text in AI applications like chatbots, semantic search, and document analysis.

## 📂 Files Included

* `length_based.py` → Splits text based on fixed length
* `text_structure_based.py` → Splits using structure (paragraphs, sentences)
* `python_code_splitter.py` → Splits Python code into logical chunks
* `semantic_meaning_splitter.py` → Splits text based on semantic meaning using embeddings

## ⚙️ Setup

Install dependencies:

```bash
pip install langchain langchain-experimental sentence-transformers python-dotenv
```

## 🚀 Usage

Run any file:

```bash
python filename.py
```

Example:

```bash
python semantic_meaning_splitter.py
```

## 💡 Notes

* Semantic splitting uses embeddings (HuggingFace recommended for free usage)
* Make sure your environment is properly set up before running

## 🎯 Use Cases

* Chatbots (RAG)
* Document search
* AI-based text processing
* Code understanding tools

---

⭐ Feel free to explore and build on top of this!
