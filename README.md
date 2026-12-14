# Basic PDF Chatbot

Upload one or more PDFs and ask questions about them. The text is split into chunks, stored in a FAISS vector store with OpenAI embeddings, and answered by GPT-4o with the chat history kept.

## Run it

```bash
pip install -r requirements.txt
```

Put your OpenAI key in `.streamlit/secrets.toml`:

```toml
OPENAI_API_KEY = "your key here"
```

```bash
streamlit run pdf_chatbot.py
```

PDFs that are scanned images have no text to read, so they won't work.
