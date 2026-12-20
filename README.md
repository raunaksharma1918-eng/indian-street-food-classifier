# Indian Street Food Classifier

A deep learning project that looks at a photo of Indian street food and predicts which dish it is.

## Dishes

- Vada Pav
- Pani Puri
- Dosa
- Jalebi
- Pav Bhaji

## Model

- **Base model:** MobileNetV2 (pretrained on ImageNet)
- **Technique:** Transfer learning with a small custom classifier on top
- **Image size:** 160 x 160 pixels
- **Framework:** TensorFlow / Keras

## Dataset

[bharat-raghunathan/indian-foods-dataset](https://huggingface.co/datasets/bharat-raghunathan/indian-foods-dataset) (Hugging Face, CC0 license)

## How to Run

1. Clone this repository.
2. Open `Deep_learning_project.ipynb` in Jupyter or Google Colab.
3. Run all cells in order.
4. To test your own photo, change the file name in the "Try your own photo" step.

## Files

- `Deep_learning_project.ipynb`: Full notebook (data loading, training, testing, prediction)
- `vada-pav-recipe.webp`: Sample image for prediction
