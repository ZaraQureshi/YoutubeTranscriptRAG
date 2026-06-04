# YouTube Transcript RAG

Retrieval-Augmented Generation (RAG) over a YouTube video transcript using LangChain, Google Gemini embeddings, and FAISS.

## What it does
1. Fetches a YouTube transcript  
2. Splits it into chunks  
3. Embeds chunks and stores them in FAISS  
4. Retrieves relevant chunks for a query  
5. Builds a prompt and generates an answer with Gemini  
6. Demonstrates a runnable chain workflow  

## Requirements
- Python 3.10+
- A valid `GEMINI_API_KEY`

## Run
Open the notebook in VS Code and run the cells in order:
```
YoutubeTranscriptRAG.ipynb
```

## Notes
- Update `video_link` to use a different YouTube video.
- If a transcript isn’t available, `TranscriptsDisabled` may be raised.
- Retrieval is similarity-based with `k=4`.
