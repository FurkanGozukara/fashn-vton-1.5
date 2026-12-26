<!-- SECOURSES:START -->
<div align="center">

# FASHN VTON v1.5: AI Virtual Try-On Without Segmentation Masks

**Virtual try-on code by FASHN AI: one photo of a person and one of a garment become a photo of the person wearing it, with about 2 GB of model weights and no mask needed.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=m4pcIeAVQD0"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This repository is made to be only used by SECourses Patreon members.** Get the SECourses 1-click installers, files and updates from Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Not a member, or want to use this repository in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [fashn-AI/fashn-vton-1.5](https://github.com/fashn-AI/fashn-vton-1.5)

FASHN VTON v1.5 is a virtual try-on model by FASHN AI. It takes a person and a garment, as a model photo or a flat product shot, and creates the picture directly in pixels, without a segmentation mask.

Our own try-on installers use another model, IDM-VTON, and our ComfyUI workflow transfers clothes with FLUX; both are linked below.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=m4pcIeAVQD0"><img src="https://img.youtube.com/vi/m4pcIeAVQD0/maxresdefault.jpg" width="100%" alt="IDM-VTON: The Most Amazing Virtual Clothing Try On Application - Open Source - 1 Click Install &amp; Use"></a><br><a href="https://www.youtube.com/watch?v=m4pcIeAVQD0"><b>IDM-VTON: The Most Amazing Virtual Clothing Try On Application - Open Source - 1 Click Install &amp; Use</b></a><br><a href="https://furkangozukara.com/videos/idm-vton-the-most-amazing-virtual-clothing-try-on-application-open/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=LeHfgq_lAXU"><img src="https://img.youtube.com/vi/LeHfgq_lAXU/maxresdefault.jpg" width="100%" alt="IDM-VTON: The Most Amazing Virtual Clothing Try On Application - RunPod - Massed Compute - Kaggle"></a><br><a href="https://www.youtube.com/watch?v=LeHfgq_lAXU"><b>IDM-VTON: The Most Amazing Virtual Clothing Try On Application - RunPod - Massed Compute - Kaggle</b></a><br><a href="https://furkangozukara.com/videos/idm-vton-the-most-amazing-virtual-clothing-try-on-application-runpod/">Chapters, notes and transcript</a></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=ZzYnhKeaJBs"><img src="https://img.youtube.com/vi/ZzYnhKeaJBs/maxresdefault.jpg" width="100%" alt="2 One-Click ComfyUI Workflows: AI Clothing Transfer + Photo to 3D Figure (FLUX)"></a><br><a href="https://www.youtube.com/watch?v=ZzYnhKeaJBs"><b>2 One-Click ComfyUI Workflows: AI Clothing Transfer + Photo to 3D Figure (FLUX)</b></a><br><a href="https://furkangozukara.com/videos/put-any-clothing-on-a-new-ai-person-then-turn-photos-into-3d-figures/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [ComfyUI Clothing Transfer & 3D Figure Workflows: 1-Click Tutorial](https://furkangozukara.com/apps/comfyui-clothing-transfer-3d-figure-workflows-1-click-tutorial/): ComfyUI workflows that transfer any clothing onto a new person and turn any person into a 3D toy figure, installed in 1 click and run with FLUX Dev models.
- [AI Image Generation and Editing Apps](https://furkangozukara.com/topics/ai-image/): Text-to-image and image editing apps and guides: Qwen Image, FLUX, HiDream, SANA, Forge, Automatic1111, InstantID, IC-Light, background removal and more.

## 🧩 Related SECourses apps and posts

- **[IDM-VTON Virtual Try-On App: Windows, Cloud & Free Kaggle Installers](https://www.patreon.com/posts/122718239)**: IDM-VTON virtual try-on app that puts any clothing, and even objects, onto a person photo, with FP16 for the best results or 4-bit quantization for low VRAM. ([guide](https://furkangozukara.com/apps/idm-vton-virtual-try-on-app-windows-cloud-free-kaggle-installers/))
- **[ComfyUI Auto Installer: 1-Click Windows, Linux & Cloud With Presets](https://www.patreon.com/posts/105023709)**: ComfyUI auto installer that sets up Sage Attention, Triton, xFormers and Flash Attention in one click, with ready presets for image, video and lip sync models. ([guide](https://furkangozukara.com/apps/comfyui-auto-installer-1-click-windows-linux-cloud-with-presets/))

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# FASHN VTON v1.5: Efficient Maskless Virtual Try-On in Pixel Space

<div align="center">
  <a href="https://fashn.ai/research/vton-1-5">
    <img src='https://img.shields.io/badge/Project-Page-1A1A1A?style=flat' alt='Project Page'>
  </a>
  <a href='https://huggingface.co/fashn-ai/fashn-vton-1.5'>
    <img src='https://img.shields.io/badge/Hugging%20Face-Model-FFD21E?style=flat&logo=HuggingFace&logoColor=FFD21E' alt='HuggingFace'>
  </a>
  <a href="">
    <img src='https://img.shields.io/badge/arXiv-Coming%20Soon-b31b1b?style=flat&logo=arXiv&logoColor=b31b1b' alt='arXiv'>
  </a>
  <a href="">
    <img src='https://img.shields.io/badge/Demo-Coming%20Soon-FFD21E?style=flat&logo=HuggingFace&logoColor=FFD21E' alt='Demo'>
  </a>
  <a href="LICENSE">
    <img src='https://img.shields.io/badge/License-Apache--2.0-gray?style=flat' alt='License'>
  </a>
</div>

by [FASHN AI](https://fashn.ai)

Virtual try-on model that generates photorealistic images directly in pixel space without requiring segmentation masks.

<p align="center">
  <img src="https://static.fashn.ai/repositories/fashn-vton-v15/results/hero_collage.webp" alt="FASHN VTON v1.5 examples" width="900">
</p>

This repo contains minimal inference code to run virtual try-on with the FASHN VTON v1.5 model weights. Given a person image and a garment image, the model generates a photorealistic image of the person wearing the garment. Supports both model photos and flat-lay product shots as garment inputs.

---

## Local Installation

We recommend using a virtual environment:

```bash
git clone https://github.com/fashn-AI/fashn-vton-1.5.git
cd fashn-vton-1.5
python -m venv .venv && source .venv/bin/activate
pip install -e .
```

### GPU Acceleration

The package includes `onnxruntime` for CPU inference. For GPU-accelerated pose detection, replace it with the GPU version:

```bash
pip uninstall onnxruntime && pip install onnxruntime-gpu
```

---

## Model Weights

Download the required model weights (~2 GB total):

```bash
python scripts/download_weights.py --weights-dir ./weights
```

This downloads:
- `model.safetensors` — TryOnModel weights from [HuggingFace](https://huggingface.co/fashn-ai/fashn-vton-1.5)
- `dwpose/` — DWPose ONNX models for pose detection

**Note:** The human parser weights (~244 MB) are automatically downloaded on first use to the HuggingFace cache folder. Set `HF_HOME` to customize the location.

---

## Usage

```python
from fashn_vton import TryOnPipeline
from PIL import Image

# Initialize pipeline (automatically uses GPU if available)
pipeline = TryOnPipeline(weights_dir="./weights")

# Load images
person = Image.open("examples/data/model.webp").convert("RGB")
garment = Image.open("examples/data/garment.webp").convert("RGB")

# Run inference
result = pipeline(
    person_image=person,
    garment_image=garment,
    category="tops",  # "tops" | "bottoms" | "one-pieces"
)

# Save output
result.images[0].save("output.png")
```

### CLI

```bash
python examples/basic_inference.py \
    --weights-dir ./weights \
    --person-image examples/data/model.webp \
    --garment-image examples/data/garment.webp \
    --category tops
```

**Note:** The pipeline automatically uses GPU if available. The try-on model weights are stored in bfloat16 and will run in bf16 precision on Ampere+ GPUs (RTX 30xx/40xx, A100, H100). On older hardware or CPU, weights are converted to float32.

See [`examples/basic_inference.py`](examples/basic_inference.py) for additional options.

---

## Categories

| Category | Description |
|----------|-------------|
| `tops` | Upper body: t-shirts, blouses, jackets |
| `bottoms` | Lower body: pants, skirts, shorts |
| `one-pieces` | Full body: dresses, jumpsuits |

---

## API

FASHN provides a suite of [fashion AI APIs](https://fashn.ai/products/api) including virtual try-on, model generation, image-to-video, and more. See the [docs](https://docs.fashn.ai/) to get started.

---

## Citation

If you use FASHN VTON v1.5 in your research, please cite:

```bibtex
@article{bochman2026fashnvton,
  title={FASHN VTON v1.5: Efficient Maskless Virtual Try-On in Pixel Space},
  author={Bochman, Dan and Bochman, Aya},
  journal={arXiv preprint},
  year={2026},
  note={Paper coming soon}
}
```

---

## License

Apache-2.0. See [LICENSE](LICENSE) for details.

**Third-party components:**
- [DWPose](https://github.com/IDEA-Research/DWPose) (Apache-2.0)
- [YOLOX](https://github.com/Megvii-BaseDetection/YOLOX) (Apache-2.0)
- [fashn-human-parser](https://github.com/fashn-AI/fashn-human-parser) ([License](https://github.com/fashn-AI/fashn-human-parser?tab=readme-ov-file#license))

