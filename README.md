<p align="center">
  <img src="project-banner.png" width="100%" alt="GPT-2 Text Generation Project Banner">
</p>

# GPT-2 Text Generation using Fine-Tuning

## Project Overview

This project demonstrates text generation using OpenAI's GPT-2 language model. The pre-trained GPT-2 model is fine-tuned on the TinyStories dataset to generate short, creative, story-like text from user-provided prompts.

The project was implemented using Python, PyTorch, Hugging Face Transformers, and Google Colab.

## Objectives

- Understand transformer-based language models.
- Fine-tune a pre-trained GPT-2 model on a custom dataset.
- Generate stories from text prompts.
- Evaluate model performance using validation loss and perplexity.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- Google Colab
- Tesla T4 GPU

## Dataset

**Dataset:** [TinyStories](https://huggingface.co/datasets/roneneldan/TinyStories)

- Training samples: 5,000
- Validation samples: 500
- Maximum token length: 256

TinyStories contains short stories written using simple vocabulary and language.

## Model Details

- Base model: GPT-2
- Model architecture: GPT-2 (124M parameters)
- Model type: Causal Language Model
- Tokenizer: GPT-2 Tokenizer
- Fine-tuning approach: Supervised language-model fine-tuning

## Training Configuration

| Parameter | Value |
|---|---|
| Epochs | 1 |
| Training batch size | 2 |
| Evaluation batch size | 2 |
| Gradient accumulation steps | 4 |
| Learning rate | 5e-5 |
| Weight decay | 0.01 |
| Maximum sequence length | 256 |
| GPU | NVIDIA Tesla T4 |
| Mixed precision | FP16 |

## Evaluation Results

| Metric | Result |
|---|---:|
| Training Loss | 2.0140 |
| Validation Loss | 1.6832 |
| Perplexity | 5.3826 |
| Training Runtime | 236.51 seconds |

## Sample Text Generation

**Input Prompt:**

Once upon a time, there was a little boy

**Generated Output:**

Once upon a time, there was a little boy called Timmy. He liked to play outside and have lots of fun with his toys! One day, he saw that the sun had set...

The fine-tuned model generates simple story-like text based on the given prompt.

More examples are available in the `outputs/` folder.

## Project Structure

```text
GPT-2-Text-Generation/
│
├── notebooks/
│   └── GPT2_Text_Generation_Internship_Task_01.ipynb
│
├── dataset/
│   └── README.md
│
├── outputs/
│   ├── README.md
│   └── sample_generations.txt
│
├── src/
│   └── README.md
│
├── requirements.txt
└── README.md
```

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/JenasJose/GPT-2-Text-Generation.git
```

2. Open the Google Colab notebook inside the `notebooks/` folder.

3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

4. Run the notebook cells sequentially to load the dataset, fine-tune GPT-2, evaluate the model, and generate stories.

A GPU runtime is recommended for faster training.

## Limitations

- The model was fine-tuned for only one epoch.
- Training used a subset of the TinyStories dataset.
- Generated stories may contain repetition, inconsistent characters, or incomplete sentences.
- Output quality depends on the input prompt and generation settings.

## Future Improvements

- Fine-tune using a larger dataset.
- Experiment with additional training epochs.
- Improve story coherence and character consistency.
- Experiment with generation parameters.
- Build a simple web interface for interactive story generation.

## Author
Jenas Jose

GitHub: JenasJose
**Jenas Jose**

GitHub: [JenasJose](https://github.com/JenasJose)
