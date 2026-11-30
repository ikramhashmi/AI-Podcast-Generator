# AI-Podcast-Generator

AI-Podcast-Generator is a Streamlit web app that turns a PDF into a podcast episode. Upload a PDF, and the app extracts its text, asks a large language model to rewrite it as a two-speaker podcast dialogue, then generates spoken audio for each speaker and joins the segments into a single MP3 episode that you can play in the browser. The repository also includes an example PDF, Attention Is All You Need, in the artifacts folder.

## Features

- Upload a PDF and extract its text with PyPDF2
- Rewrite the text as a two-speaker podcast dialogue with an LLM
- Two different voices: gTTS for Speaker 1 and Microsoft Edge TTS (en-GB-RyanNeural) for Speaker 2
- Audio segments are joined with ffmpeg into podcast_episode.mp3
- Play the finished episode in the Streamlit app
- Saves the formatted dialogue to formatted_podcast_script.txt, with each speaker's lines in speaker_1.txt and speaker_2.txt

## Tech stack

- Python, Streamlit
- PyPDF2 for PDF text extraction
- OpenRouter API with the meta-llama/llama-4-maverick:free model for the dialogue
- gTTS and edge-tts for text to speech
- ffmpeg (ffmpeg-python) to join the audio segments
- python-dotenv for the API key

## Setup

```bash
git clone https://github.com/ikramhashmi/AI-Podcast-Generator.git
cd AI-Podcast-Generator
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Install ffmpeg on your system as well, because ffmpeg-python is only a wrapper and needs the ffmpeg program. Then create a `.env` file in the project folder with your OpenRouter API key, using the variable name the code reads:

```
api_key=your_openrouter_api_key
```

## Run

```bash
streamlit run app.py
```

Upload a PDF, click Generate Podcast Episode, and listen to the episode in the app. The finished audio is saved as podcast_episode.mp3.
