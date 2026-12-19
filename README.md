# What if AI could turn what it sees into what we hear?

## 🐾 Beyond Pixels: Animal Recognition with Sound

An interactive computer vision experiment that connects image classification with audio playback. Upload an animal image, explore what a pretrained neural network predicts, and hear a corresponding animal sound when a supported label is matched.

**Developed by:** Alaa Eshfaq Shuftai

## 💡 From a quick prototype to Python

I began with Google Teachable Machine to train a quick animal-image classification prototype and explore the use of pretrained models. I then implemented the idea independently in Python using MobileNetV2 with ImageNet weights.

Rather than stopping at a predicted label, I connected visual recognition to sound, exploring how different media can work together in an interactive AI application.

## 🧠 My technical contributions

- Prototyped animal image classification with Teachable Machine.
- Implemented pretrained MobileNetV2 inference using TensorFlow and Keras.
- Developed reusable functions for image preprocessing, prediction, and visualization.
- Resized images to 224 × 224 and applied MobileNetV2-specific preprocessing.
- Decoded the top-five ImageNet predictions and visualized their probabilities using horizontal bar charts.
- Designed keyword-based matching between predicted labels and animal audio files.
- Built an event-driven image upload interface using ipywidgets.
- Integrated automatic audio playback using IPython display utilities.

## 🔍 How does a picture become a sound?

```text
Upload image
    ↓
Resize and preprocess
    ↓
MobileNetV2 inference
    ↓
Decode top-five predictions
    ├── Visualize prediction probabilities
    └── Match animal keywords → Play corresponding audio
```

The notebook searches the top-five predicted labels for supported animal keywords. When a match is found, it attempts to play the associated MP3 file automatically.

| Supported animal | Audio file |
| --- | --- |
| 🦁 Lion | `lion.mp3` |
| 🐘 Elephant | `elephant.mp3` |
| 🐅 Tiger | `tiger.mp3` |
| 🐸 Frog | `frog.mp3` |
| 🐼 Panda | `panda.mp3` |

## 🛠️ Technology stack

| Tool | Purpose |
| --- | --- |
| Google Teachable Machine | Rapid initial prototyping |
| Python | Application logic |
| TensorFlow / Keras | Pretrained MobileNetV2 inference |
| NumPy / Pillow | Image preparation |
| Matplotlib | Prediction visualization |
| ipywidgets | Interactive upload interface |
| IPython.display | Image display and audio playback |
| Google Colab | Notebook environment |

## 🚀 Try the project

1. Open [`Week6.ipynb`](Week6.ipynb) in Google Colab.
2. Make the five MP3 files listed above available in the notebook's working directory.
3. Run the notebook cells in order. An internet connection may be needed to download pretrained weights.
4. Upload an animal image using the interactive widget.
5. Explore the predicted labels, probability chart, and audio response.

The upload handler uses the ipywidgets 7 dictionary-style API. With ipywidgets 8, the handler may need adaptation. Audio autoplay also depends on browser permissions.

## 📂 Repository contents

- `Week6.ipynb` — Python implementation and interactive workflow.
- `README.md` — Project documentation.

The audio assets and original Teachable Machine prototype are not included in the supplied files.

## 🌱 Beyond the prototype

This project combines visual inference with rule-based audio output; it is not a jointly trained multimodal model. The Python implementation uses pretrained ImageNet weights without additional training or fine-tuning. Keyword matching is limited to the configured animals and does not apply a confidence threshold.

Future improvements could include broader animal coverage, confidence-aware audio selection, robust image and missing-file handling, and a dedicated web interface.

---

*Recognition becomes more engaging when a prediction is not just displayed, but experienced.*
