# Handwritten Photo-to-Text Recognition with TrOCR

This project converts photographs of short handwritten English lines into editable digital text.I used pretrained Microsoft TrOCR handwriting models and evaluates how preprocessing, model size, and fine-tuning affect recognition accuracy.

## Project overview

The system follows this workflow:

1. Load a cropped photograph containing one handwritten line.
2. Apply grayscale autocontrast to make the ink stand out from the paper and grid lines.
3. Pass the image through a pretrained TrOCR model.
4. Decode the model output into a text transcription.

The custom dataset contains **101 labeled images from three writers**. Writers 1 and 2 are used for training and validation, while writer 3 is held out for the final unseen-writer test.

![Example handwriting and predictions](qualitative.png)

## Main experiments

- Raw images versus grayscale autocontrast
- TrOCR-small versus TrOCR-base
- Zero-shot TrOCR-small versus a fine-tuned TrOCR-small checkpoint
- Evaluation on a completely unseen writer

Performance is measured with (CER), (WER), and exact-line accuracy. 

## Results

| Experiment | Normalized CER | Normalized WER | Exact-line accuracy |
|---|---:|---:|---:|
| TrOCR-small, raw images | 0.643 | 0.842 | 5.0% |
| TrOCR-small, autocontrast | 0.131 | 0.271 | 32.7% |
| TrOCR-base, autocontrast | **0.079** | **0.199** | **44.6%** |
| Zero-shot TrOCR-small, unseen writer | 0.080 | 0.226 | 29.0% |
| Fine-tuned TrOCR-small, unseen writer | 0.327 | 0.587 | 0.0% |

Overall, this project shows that a pretrained handwriting model can turn phone photographs into useful digital text even with a small custom dataset. Autocontrast made the largest improvement to TrOCR-small, while TrOCR-base with autocontrast produced the best overall results: normalized CER of 0.079, normalized WER of 0.199, and 44.6\% normalized exact-line accuracy.

Fine-tuning produced the opposite result from what I originally expected. Training on 56 lines from two writers made the model worse on the third writer, raising normalized CER to 0.327 and reducing exact matches to zero. Based on these experiments, the most reliable version of the system is the pretrained TrOCR-base model with autocontrast and no project-specific fine-tuning.

The next step would be to collect hundreds or thousands of lines from more writers. I would also add automatic page and line detection and test a fine-tuning method that changes fewer model parameters. The project ultimately showed both what worked and what did not: simple preprocessing and a stronger pretrained model helped, while full fine-tuning on a narrow dataset reduced generalization.

Github link: https://github.com/DRashid47/handwriting-ocr-final-project


## Setup

Python 3.9 or newer is recommended.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Running the project

Start Jupyter from the repository folder:

```bash
jupyter notebook final_project.ipynb
```


## Dataset notes

The dataset includes different handwriting styles, ink colors, capitalization, paper types and writers.

## Author

Dawud Rashid
