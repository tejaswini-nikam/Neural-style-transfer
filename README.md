# ai-nst-project

# 🎨 Neural Style Transfer (AdaIN)

A web application that blends the content of one image with the artistic style of another, using Adaptive Instance Normalization (AdaIN) — implemented with PyTorch and served through a Flask web app.

## Overview

This project implements real-time arbitrary style transfer based on the AdaIN technique, which aligns the mean and variance of content image features with those of a style image to transfer artistic style — without needing to train a separate model per style. Users can upload their own content and style images, adjust the style strength, and download the stylized result.

## Features

- 🖼️ **Upload any content + style image** to generate a stylized output
- 🎚️ **Adjustable style strength (alpha)** — control how strongly the style is applied
- 🖌️ **Built-in style gallery** — 19 preset artistic styles to choose from without needing your own images
- ⚡ **Fast inference** using a pretrained VGG encoder-decoder architecture
- 📥 **Download stylized results** directly from the browser

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Flask, Flask-WTF, Flask-Bootstrap |
| Deep Learning | PyTorch, Torchvision |
| Model | VGG-based Encoder + Custom Decoder (AdaIN) |
| Image Processing | Pillow |
| Deployment | Gunicorn (Procfile included for Render/Heroku-style hosting) |

## How AdaIN Works

Adaptive Instance Normalization transfers style by:
1. Extracting content and style feature maps using a pretrained VGG encoder
2. Aligning the content features' channel-wise mean and variance to match the style features
3. Decoding the resulting feature map back into an image using a trained decoder

The `alpha` parameter blends between the original content features and the fully stylized features, giving fine control over style intensity.

## Project Structure

```
ai-nst-project/
├── NST_Code/
│   ├── app.py                          # Flask application
│   ├── utils/
│   │   ├── models.py                   # VGG Encoder + Decoder architecture
│   │   └── utils.py                    # AdaIN + mean/std calculation
│   ├── experiment/final_exp/           # Pretrained decoder weights
│   ├── style_data/                     # Preset style images
│   ├── content_data/                   # Sample content images
│   ├── templates/index.html            # Web UI
│   └── vgg_normalised.pth              # Pretrained VGG encoder weights
├── requirements.txt
└── Procfile                            # For deployment (gunicorn)
```

## Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/tejaswini-nikam/Neural-style-transfer.git
   cd Neural-style-transfer/NST_Code
   ```

2. **Create a virtual environment** (Python 3.11 recommended)
   ```bash
   python -m venv venv
   venv\Scripts\activate      # Windows
   source venv/bin/activate   # Mac/Linux
   ```

3. **Install dependencies**
   ```bash
   pip install -r ../requirements.txt
   ```

4. **Run the app**
   ```bash
   python app.py
   ```

5. Open `http://localhost:5000` in your browser.

## Usage

1. Upload a **content image** (the photo you want to restyle)
2. Upload a **style image**, or pick one from the built-in gallery
3. Adjust the **style strength** slider
4. Click **Transfer Style** and view/download your result

## Notes

- Best results come from pairing images with distinct structures — e.g., landscapes or objects as content paired with abstract/textured paintings as style. Face-to-face style transfers can produce more abstract, less photorealistic results due to how AdaIN blends fine facial detail with style texture.
- Supported formats: PNG, JPG, JPEG, WEBP, JFIF

## Future Improvements

- Deploy to a cloud platform with sufficient memory for PyTorch inference
- Add high-resolution output option
- Side-by-side before/after comparison view

---

⭐ If you found this project interesting, feel free to star the repo!
