# ai-slide-voiceover
AI-powered text-to-speech system that converts slide-based scripts from Excel into individual voice-over audio files using Coqui XTTS-v2.
# Text-to-Speech Voice Over using Coqui XTTS-v2

An AI-powered text-to-speech system that converts slide-based presentation scripts into individual voice-over audio files using the Coqui XTTS-v2 multilingual speech synthesis model.

## Overview

This project takes an Excel file containing slide numbers and corresponding presentation text, processes the text, and generates a separate `.wav` voice-over file for each slide.

The project uses the **Coqui XTTS-v2** multilingual TTS model with GPU acceleration through PyTorch and CUDA.

## Features

* Converts presentation text into natural-sounding speech
* Reads slide scripts directly from an Excel file
* Generates one audio file per slide
* Automatically splits long text into smaller chunks
* Combines multiple generated chunks into a single audio file
* Adds short pauses between combined audio segments
* Supports GPU acceleration
* Uses XTTS-v2 multilingual text-to-speech
* Automatically creates an organized output directory

## Input Format

The input Excel file should contain two columns:

| Slide Number | Text                                                                        |
| ------------ | --------------------------------------------------------------------------- |
| 1            | Introduction to Recurrent Neural Networks                                   |
| 2            | An RNN is a type of neural network designed for sequential data.            |
| 3            | Traditional neural networks cannot effectively handle sequence information. |

## Technologies Used

* Python 3.11
* Coqui TTS
* XTTS-v2
* PyTorch
* CUDA
* Pandas
* OpenPyXL
* Pydub
* FFmpeg
* Google Colab

## System Requirements

For the recommended Google Colab setup:

* GPU runtime
* NVIDIA GPU such as Tesla T4
* Python 3.11
* CUDA-compatible PyTorch environment

The notebook specifically uses a Python 3.11 environment because the Coqui TTS setup requires Python below 3.12.

## How It Works

1. Create an Excel file containing slide numbers and text.
2. Open the notebook in Google Colab.
3. Select a GPU runtime.
4. Set up the Python 3.11 environment.
5. Install the required dependencies.
6. Check GPU and CUDA availability.
7. Load the XTTS-v2 model.
8. Upload the Excel script.
9. Process each slide's text.
10. Generate the voice-over audio.
11. Save each slide as a `.wav` file.
12. Download the generated audio files.

## Output

The generated files follow this naming format:

```text
Damien Black/
├── page_1.wav
├── page_2.wav
├── page_3.wav
├── ...
└── page_17.wav
```

Longer slide scripts are automatically divided into smaller chunks and then combined into one final audio file.

## Main Model

**XTTS-v2**

The project uses:

```text
tts_models/multilingual/multi-dataset/xtts_v2
```

The model is loaded onto CUDA for GPU-accelerated inference.

## Project Structure

```text
xtts-v2-slide-voiceover/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── text_to_speech_voiceover.ipynb
│
├── scripts/
│   └── run_tts.py
│
├── data/
│   └── sample_script.xlsx
│
└── outputs/
```

## Example

Input:

```text
Slide Number: 1
Text: Recurrent Neural Networks. A Deep Dive into Sequential Data Processing.
```

Output:

```text
page_1.wav
```

The same process is repeated for each slide in the Excel file.

## Important Notes

* GPU acceleration is strongly recommended.
* The XTTS-v2 model requires significant computational resources.
* The first model load downloads the required model files.
* Do not upload large generated audio files or private input data to the repository.
* Use a sample Excel file instead of uploading personal or copyrighted presentation content.

## Academic Project

This project was developed as part of an NLP course assignment and demonstrates the application of modern deep-learning-based text-to-speech technology for presentation voice-over generation.

## License

This repository contains the project implementation and notebook. Please review the licensing terms of the underlying Coqui TTS / XTTS-v2 model before redistributing model files or generated content.
