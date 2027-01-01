# ASL Hand Sign Recognition

Hold up a hand sign and your webcam reads the letter. A small neural network looks at each frame and shows its best guess with a confidence score.

| V | W |
|---|---|
| ![A raised V sign, labelled V with 99.99% confidence](images/sign-v.png) | ![A raised W sign, labelled W with 99.76% confidence](images/sign-w.png) |

This was a six-person team project at KIIT, finished in April 2025. The team split 36 signs (A to Z and 0 to 9) into six groups and trained one model for each. **This repo has the code for one group: G, H, I, J, K and L.** The pictures above come from the project report and show the S to X group.

## How it works

1. **Collect:** `createdata.py` opens the webcam and saves 128×128 grayscale photos of each sign.
2. **Split:** `split.py` puts 80% of the photos in a training set and 20% in a validation set.
3. **Train:** `Cnn Training Model.ipynb` trains a convolutional neural network with four convolution layers (13.4 million parameters) for 100 epochs.
4. **Recognise:** `realtimedetection.py` runs the trained model on the live webcam picture.

Built with Python, Keras, TensorFlow and OpenCV.

## Results

| Training photos | Validation photos | Validation accuracy |
|---|---|---|
| 480 | 126 (21 per letter) | 100% |

![Loss falls to zero and accuracy rises to 100% within about 30 epochs](images/training.png)

**Read that 100% with care.** The validation photos were picked at random from the same sets as the training photos, so the two are probably very alike. It doesn't show how well the model does with a new person's hands, another background or different lighting.

The report also tries ResNet50 on the same task. It did worse than this smaller network.

## Run it

The photos and the trained model are not in this repo, so you collect your own photos and train first. You need Python, a webcam and a Google account for Colab.

```bash
pip install tensorflow opencv-python split-folders
```

**1. Take the photos.** Hold your hand inside the white box and press `g`, `h`, `i`, `j`, `k` or `l` to save a photo of that sign. Aim for about 100 of each. Press `Ctrl+C` in the terminal to stop.

```bash
python createdata.py
```

**2. Split them.**

```bash
python split.py
```

**3. Train.** Upload the `splitdataset48x48` folder to `MyDrive/dataset/` in Google Drive, open the notebook in Colab and run every cell. Then run this in a new cell, because the webcam script looks for these two file names:

```python
with open("signlanguagedetectionmodel48x48.json", "w") as f:
    f.write(model.to_json())
model.save("signlanguagedetectionmodel48x48.h5")
```

Download both files into this folder.

**4. Try it.** Hold your hand inside the orange box. Press `Ctrl+C` in the terminal to stop.

```bash
python realtimedetection.py
```

The file names say `48x48`, but the photos and the model use 128×128.

## Limits

- It knows six letters, and always answers with one of them, even when no hand is in view.
- It reads single frames. In ASL, J is drawn in the air, so the model only learns one still pose of it.

## Report

The full write-up, with the team's names, is in [`Minor Project.docx`](Minor%20Project.docx).
