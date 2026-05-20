# 🖼️ Image Captioning App

A web app that generates captions from images using 
the BLIP model and Gradio.

## Features
- Upload any image and get an AI-generated caption
- Built with BLIP (Salesforce) + Gradio
- URL scraper that auto-captions images from any webpage

## Setup

### Requirements
- Python 3.11

### Installation
```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/image-captioning-app.git
cd image-captioning-app

# Create and activate virtual environment
python -m venv my_env
my_env\Scripts\Activate.ps1   # Windows
source my_env/bin/activate     # Mac/Linux

# Install dependencies
pip install -r requirements.txt

# Run
python image_captioning_app.py
```

Open browser at: http://localhost:7860

## Files
- `image_captioning_app.py` — Main Gradio app
- `image_cap.py` — Basic BLIP caption script
- `automate_url_captioner.py` — Scrapes and captions images from URLs