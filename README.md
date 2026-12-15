# TensorFlow.js Image Detector

Classify an image or find the objects inside it, entirely in the browser.
Nothing is uploaded: the models run locally on the visitor's machine.

## Features

- **Classify** — MobileNet predicts what the photo shows, with confidence scores.
- **Detect objects** — COCO-SSD draws a box around each object it finds.
- Drag and drop, or pick a file.
- Indonesian interface.

## Running it

Open `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## How it works

TensorFlow.js, MobileNet and COCO-SSD are loaded from jsDelivr; the image is read
with `FileReader`, drawn to a canvas and passed to the model. The first load pulls
a few megabytes of model weights, so give it a moment.

## Notes

The page title says "Detektor Gambar AI" (AI image detector), but the model does
image recognition, not AI-image detection. It tells you what is in a photo.
