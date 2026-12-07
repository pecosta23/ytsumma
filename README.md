# YtSumma

Turn any YouTube video into a **bullet-point PDF summary**, fully **offline** (no API keys).

```
YouTube URL ──► yt-dlp (audio) ──► Whisper (speech-to-text) ──► Llama 2 7B, GGUF via llama.cpp ──► PDF (fpdf)
```

## Why

Long talks and classes are slow to review. Running everything locally keeps it free and private.

## Run it

```bash
pip install -r requirements.txt      # needs ffmpeg installed
# download a GGUF model to ./models/llama-2-7b-chat.Q4_0.gguf
python main.py
```

## Stack

yt-dlp · OpenAI Whisper · llama-cpp-python · fpdf

## Next steps

- Chunk long transcripts (map-reduce summary) instead of truncating at 6k chars
- Swap Llama 2 for a newer small instruct model
