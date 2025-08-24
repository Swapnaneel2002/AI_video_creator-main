# 🎬 AI Video Creator

An **autonomous AI storytelling system** that generates **narrated short videos** with expressive voices, themed ambient sound effects, background music, and high-quality scene visuals. Ideal for creative, educational, and entertainment use cases.

---

## ✨ Overview

This project automatically generates **two themed videos** per run, using a combination of powerful open-source models:

- 🧠 **Mistral-7B** – for structured story generation (6-sentence plot)
- 🖼️ **Stable Diffusion** – for generating realistic scene images
- 🗣️ **Bark** – for expressive text-to-speech narration
- 🎧 **Stable Audio Open** – for ambient sound effects and background music
- 🎞️ **MoviePy** – for compiling images, narration, and sound into videos

---

## 🎥 Features

- ✅ **Two complete 30-second videos** per execution
- ✅ **Themed storytelling**: includes genres like `dark fantasy`, `medieval`, etc.
- ✅ **Scene-by-scene sync** between narration, subtitles, ambient SFX, and image
- ✅ **Title screen** with theme-specific background music
- ✅ **Smooth transitions** and stylized subtitles
- ✅ Works **offline with local models** or in **Google Colab with GPU**

---

## ⚙️ Requirements

- Python 3.9+
- NVIDIA GPU (local or Colab T4/A100 preferred)
- CUDA 12.1 support (for PyTorch)

### 🧩 Python Libraries

Install dependencies via `pip` or use the Colab install commands below:

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
pip uninstall -y sentence-transformers
pip install --quiet git+https://github.com/Stability-AI/stable-audio-tools.git
pip install --upgrade --quiet --no-deps protobuf==5.29.1 einops
pip install transformers==4.41.2
pip install diffusers==0.27.2
pip install bitsandbytes==0.43.1
pip install accelerate==0.30.1
pip install moviepy==1.0.3
pip install soundfile==0.12.1
pip install pydub==0.25.1
pip install git+https://github.com/suno-ai/bark.git
pip install peft==0.9.0
pip install huggingface_hub==0.25.2
apt-get install -y imagemagick
apt-get install -y fonts-dejavu-core
pip install numpy==1.26.4
