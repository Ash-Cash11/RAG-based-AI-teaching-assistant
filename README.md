# Local RAG Teaching Assistant

A local Retrieval-Augmented Generation (RAG) pipeline that converts course videos into timestamped Q&A answers using **FFmpeg**, **OpenAI Whisper**, **Ollama**, and **scikit-learn**.

## Features

* Extracts audio tracks from local course videos.
* Transcribes and translates audio into timestamped JSON chunks with Whisper (`large-v2`).
* Generates vector embeddings locally via Ollama (`bge-m3`).
* Answers user questions with exact video/timestamp references using cosine similarity and Ollama (`llama3.2`).

## Project Structure

```text
├── video_to_mp3.py        # Converts videos/ -> audios/ using ffmpeg
├── mp3_to_json.py         # Transcribes audios/ -> jsons/ using Whisper
├── preprocess_json.py     # Embeds JSON chunks -> embeddings.joblib via Ollama
├── process_incoming.py    # Retrieves top chunks and generates an answer
├── requirements.txt       # Python dependencies
└── .gitignore             # Excludes media, large artifacts, and caches
```

## Prerequisites

* **Python 3.9+**
* **FFmpeg** installed and available in your system `PATH`
* **Ollama** installed and running locally

Pull the required Ollama models:

```bash
ollama pull bge-m3
ollama pull llama3.2
```

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Ash-Cash11/RAG-based-AI-teaching-assistant.git
   cd RAG-based-AI-teaching-assistant
   ```

2. Install Python dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. **Add Course Videos**

   Place your video files inside a `videos/` folder in the project root.

2. **Extract Audio**

   ```bash
   python video_to_mp3.py
   ```

   Outputs `.mp3` files into `audios/`.

3. **Transcribe Audio to JSON**

   ```bash
   python mp3_to_json.py
   ```

   Creates timestamped transcript JSON files inside `jsons/`.

4. **Build Embeddings**

   Ensure Ollama is running, then run:

   ```bash
   python preprocess_json.py
   ```

   Saves the embedded transcript dataframe to `embeddings.joblib`.

5. **Ask a Question**

   ```bash
   python process_incoming.py
   ```

   Enter your question when prompted. The script retrieves the top 5 matching transcript chunks via cosine similarity, sends the context to `llama3.2`, and writes the prompt and final answer to `prompt.txt` and `response.txt`.

## Notes

* Large media files (`videos/`, `audios/`), full transcript dumps (`jsons/`), and generated artifacts (`embeddings.joblib`) are excluded from version control via `.gitignore`.
* Make sure Ollama is running locally before executing `preprocess_json.py` or `process_incoming.py`.