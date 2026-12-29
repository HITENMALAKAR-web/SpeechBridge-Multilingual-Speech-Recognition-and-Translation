# SpeechBridge — Multilingual Speech Recognition and Translation

**WiDS 6.0 | IIT Bombay | Mentor: Hiten Malakar**

## Project Overview

SpeechBridge is an end-to-end multilingual speech recognition and
translation project that aims to bridge language barriers through
deep learning and natural language processing.

The objective is to build a system that takes a speech recording as
input, automatically identifies the spoken language, generates its
transcription in the original language, and translates the text into
a language selected by the user.

The project combines Automatic Speech Recognition (ASR), Language
Identification (LID), Parameter-Efficient Fine-Tuning (PEFT), and
Neural Machine Translation (NMT).

Instead of relying on a single speech recognition model, we explore
a hybrid architecture that uses specialized models for Indian and
international languages.

## Project Architecture

```mermaid
flowchart TD
    A[Speech Input] --> B[Audio Preprocessing]
    B --> C[Whisper Language Detection]
    C --> D{Detected Language}
    D -->|Indian Language| E[AI4Bharat IndicConformer]
    D -->|International Language| F[Fine-Tuned Whisper Small]
    E --> G[Original Language Transcript]
    F --> G
    G --> H[NLLB-200 Translation]
    H --> I[Translated Text]
    G --> J[Application Interface]
    I --> J
```

## Key Features

- Automatic spoken language identification.
- Multilingual speech-to-text transcription.
- Support for 14 Indian and international languages.
- Parameter-efficient fine-tuning of Whisper using LoRA.
- Hybrid speech recognition using Whisper and IndicConformer.
- Multilingual neural machine translation.
- Evaluation of pretrained and fine-tuned models.
- Development of a mobile-friendly application prototype.

## Supported Languages

| Indian Languages | International Languages |
|---|---|
| Hindi | English |
| Marathi | French |
| Bengali | Spanish |
| Gujarati | German |
| Tamil | Japanese |
| Telugu | Korean |
| Kannada | Portuguese |

## Models and Dataset

| Model / Dataset | Application |
|---|---|
| Whisper Small | International speech recognition and language identification |
| IndicConformer-600M | Pretrained Indian language speech recognition |
| NLLB-200 | Multilingual text translation |
| Google FLEURS | Speech recognition fine-tuning and evaluation |

Whisper Small is fine-tuned using Low-Rank Adaptation (LoRA),
allowing us to adapt the model while updating only a small
fraction of its original parameter count.

IndicConformer is used as a pretrained model due to its specialized
capabilities in Indian language speech recognition.

## Learning Objectives

Throughout this project, mentees will develop an understanding of:

- Neural networks, PyTorch and Transformer architectures.
- Audio signal processing and feature extraction.
- Automatic speech recognition.
- Multilingual tokenization and sequence-to-sequence learning.
- Transfer learning and parameter-efficient fine-tuning.
- Language identification and model routing.
- Neural machine translation.
- Model evaluation and application deployment.

## Project Roadmap

| Week | Focus | Deliverable |
|---|---|---|
| [Week 1](week1/README.md) | Deep Learning and Audio Fundamentals | Understanding neural networks, Transformers and audio preprocessing |
| [Week 2](week2/README.md) | Multilingual ASR and Whisper Fine-Tuning | Working hybrid speech recognition pipeline |
| Week 3 | Neural Machine Translation | Integration of NLLB-200 with the ASR pipeline |
| Week 4 | Application Development | Mobile-friendly speech recognition and translation prototype |

## Evaluation Metrics

The speech recognition pipeline will be evaluated using:

- Word Error Rate (WER)
- Character Error Rate (CER)
- Language Identification Accuracy
- Known-language vs automatic-language recognition performance
- Pretrained vs fine-tuned model performance

The objective is to understand the strengths and limitations of
the individual models rather than simply achieving a lower
error rate.

## Tools and Technologies

- Python
- PyTorch
- Hugging Face Transformers and Datasets
- PEFT / LoRA
- OpenAI Whisper
- AI4Bharat IndicConformer
- NLLB-200
- Librosa
- NumPy, Pandas and Matplotlib
- JiWER
- ONNX Runtime

## Weekly Study Material

Detailed study notes, video lectures and learning resources
are provided through Notion.

Each weekly folder contains the learning objectives, study
material links, assignment instructions and starter code
where applicable.

## Getting Started

1. Fork this repository.
2. Go through the corresponding weekly study material.
3. Open the assignment notebook on Kaggle or Google Colab.
4. Enable GPU and Internet access when required.
5. Complete the assignment and answer the conceptual questions.
6. Submit your completed work through a pull request.

Refer to the [submission guidelines](submissions/README.md)
for detailed instructions.

## Prerequisites

Basic familiarity with Python and machine learning is helpful.
However, the project is structured to gradually introduce
the required deep learning and speech processing concepts.

## Project Status

- [x] Deep Learning and Audio Fundamentals
- [x] ASR pipeline and Whisper fine-tuning notebook prepared
- [ ] Neural Machine Translation integration
- [ ] Application development
- [ ] Final evaluation and demonstration

## References

- [OpenAI Whisper](https://github.com/openai/whisper)
- [AI4Bharat IndicConformer](https://github.com/AI4Bharat/IndicConformerASR)
- [Google FLEURS](https://huggingface.co/datasets/google/fleurs)
- [Hugging Face Audio Course](https://huggingface.co/learn/audio-course)
- [NLLB-200](https://huggingface.co/facebook/nllb-200-distilled-600M)

---

Developed as part of Winter in Data Science (WiDS 6.0),
IIT Bombay.
