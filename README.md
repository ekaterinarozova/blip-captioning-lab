# Image Captioning with BLIP

Course exercises that generate captions for images with the `Salesforce/blip-image-captioning-base` model.

## Files

| File | What it does |
|---|---|
| `image_cap.py` | Captions one image, `image.png` |
| `image_captioning_app.py` | Gradio web app: upload an image and get a caption |
| `local_captioner.py` | Captions all JPG and PNG images in a folder |
| `automate_url_captioner.py` | Captions the images on a web page |
| `hello.py` | Small Gradio "hello" demo |
| `captions.txt`, `captions_local.txt` | Example output |

## Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install torch transformers gradio pillow numpy requests beautifulsoup4
```

The first run downloads the model.

## Usage

```bash
python3 image_captioning_app.py
```

Then open `http://127.0.0.1:7860`.

Before running `local_captioner.py`, set `image_dir` in the file to your own image folder.
