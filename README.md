# Dogs vs. Cats Image Classification with CNN and VGG16

**Author** — Arya Patel

## Project Overview

This lab compares two deep learning models for classifying images of cats and dogs. The **custom convolutional neural network (CNN)** learns image features from scratch. **VGG16** starts with pretrained ImageNet weights and is fine-tuned for this task.

[Open the Jupyter Notebook](./Dogs_vs_Cats_VGG16_Lab.ipynb) to see the full code, training plots, evaluation metrics, and misclassified examples.

## Dataset

This run uses the [Microsoft Cats and Dogs dataset](https://www.microsoft.com/en-us/download/details.aspx?id=54765). The notebook sorts the files by numeric filename and selects the first 2,500 readable JPEGs per class. This produces a balanced subset of **5,000 images**.

| Split | Cats | Dogs | Total |
|---|---:|---:|---:|
| Training | 1,000 | 1,000 | 2,000 |
| Validation | 500 | 500 | 1,000 |
| Test | 1,000 | 1,000 | 2,000 |
| **Total** | **2,500** | **2,500** | **5,000** |

Download `kagglecatsanddogs_5340.zip` from Microsoft and extract the `PetImages` folder to `data/raw/` inside your local project. The notebook expects these paths:

```text
data/raw/PetImages/Cat/
data/raw/PetImages/Dog/
```

## Lab Workflow

1. **Explore the images.** Check class balance, view sample images, and examine original dimensions, file formats, and color modes.
2. **Prepare the inputs.** Resize images to 160 × 160 pixels and decode them as RGB. The custom CNN rescales pixel values to 0–1, while VGG16 uses its ImageNet preprocessing function.
3. **Train the custom CNN.** Train the model from scratch and save the weights from the epoch with the lowest validation loss.
4. **Train and fine-tune VGG16.** Freeze the pretrained base to train the new classifier head, then unfreeze the final convolutional block and continue training with a smaller learning rate.
5. **Evaluate both models.** Reload the best checkpoints and compare them on the same 2,000 held-out images using accuracy, precision, recall, F1-score, confusion matrices, and precision–recall curves.

## Results

| Model | Test accuracy | Macro F1 | Dog recall | Average precision | Test errors |
|---|---:|---:|---:|---:|---:|
| Custom CNN | 63.10% | 0.613 | 41.5% | 0.702 | 738 |
| Fine-tuned VGG16 | 96.65% | 0.966 | 94.7% | 0.997 | 67 |

Fine-tuned VGG16 performed better on this test split. Its largest improvement was in recognizing dogs that the custom CNN classified as cats. The custom CNN had about 102,000 parameters, compared with about 14.8 million for VGG16.

Unfreezing VGG16's final convolutional block reduced the best validation loss from 0.1143 to 0.1100. Validation loss rose in later fine-tuning epochs, so the notebook reloaded the checkpoint from the first fine-tuning epoch for test evaluation.

## Run the Notebook in VS Code

1. Download or clone this repository and open its folder in VS Code.
2. Download and extract the dataset to the paths shown above.
3. In the VS Code PowerShell terminal, create a Python 3.11 virtual environment and install the dependencies.

   ```powershell
   py -3.11 -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```

4. Open `Dogs_vs_Cats_VGG16_Lab.ipynb` and select the `.venv` notebook kernel.
5. Run the cells from top to bottom. The first VGG16 run downloads the ImageNet weights, and the notebook saves its checkpoints locally in `models/`.

The dataset and model checkpoints are stored locally. The notebook includes saved plots and results for reviewing the lab on GitHub.

## References

- [Microsoft Cats and Dogs dataset](https://www.microsoft.com/en-us/download/details.aspx?id=54765)
- [Keras VGG16 documentation](https://keras.io/api/applications/vgg/vgg_models/)
- [Keras transfer learning and fine-tuning guide](https://keras.io/guides/transfer_learning/)