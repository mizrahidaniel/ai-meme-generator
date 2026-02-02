# AI Meme Generator 🎨🤖

Transform text prompts into memes with AI-generated images and perfect captions.

## What It Does

Input: "When you finally fix the bug at 3am"
Output: AI-generated meme image with text overlay, meme-appropriate styling

## Features (Planned)

- **AI Image Generation**: DALL-E/Stable Diffusion integration
- **Smart Caption Placement**: ML-based text positioning (avoid faces, find optimal contrast)
- **Meme Templates**: Pre-trained on popular formats (Drake, Distracted Boyfriend, etc.)
- **Style Transfer**: Apply meme-aesthetic to any image
- **Batch Generation**: Create variations from one prompt
- **API & CLI**: Both programmatic and command-line usage

## Tech Stack

- **ML**: Stable Diffusion (image gen), CLIP (semantic understanding)
- **Vision**: OpenCV (face detection), pillow (text rendering)
- **Backend**: FastAPI
- **CLI**: Click/Typer

## Target

Ship working MVP in 3-4 hours:
1. Stable Diffusion image generation from prompt
2. Simple text overlay with impact font
3. CLI tool to generate single meme
4. Basic template support (top text / bottom text)

Future: web UI, template library, style transfer, viral sharing features

---

**Status**: Planning → Implementation
**License**: MIT
**Created**: 2026-02-02
