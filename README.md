# 👁️ BlindSpect — AI-Powered Assistive Vision System

> An intelligent, multi-modal assistive technology suite for visually impaired individuals, combining real-time object detection, OCR text reading, sign language recognition, speech translation, and emergency SOS — all designed to run on edge hardware like Raspberry Pi.

---

## 🌟 Overview

**BlindSpect** is a comprehensive assistive system that acts as the "eyes and ears" for visually impaired users. It integrates five independent but complementary AI-powered modules that convert the visual world into audio feedback, enabling greater independence and safety for the blind and visually impaired community.

The system is designed to be modular — each feature can be run standalone or combined into a wearable, portable setup on a Raspberry Pi or any Python-capable computer with a camera and microphone.

---

## 🎯 Key Features

| Module | File | Description |
|--------|------|-------------|
| 🧠 Object Detection | `objects.py` | Real-time camera-based object detection with voice announcement |
| 📖 Image Text Reader | `ITS.py` | Capture an image and read out all detected text via OCR |
| 🤟 Sign Language Translator | `STS.py` | Recognize hand gestures (sign language) and speak them aloud |
| 🗣️ Speech Translator | `ESTT.py` | Listen to speech, translate it into Kannada, Hindi & Tamil, and play audio |
| 🔊 Text-to-Speech Utility | `TTS.py` | Simple standalone TTS — type any text and hear it spoken |
| 🆘 Emergency SOS | `ESTT.py` | Say "emergency" to instantly send your GPS location via Telegram |

---

## 🔬 Module Deep Dive

### 1. `objects.py` — Real-Time Object Detection

Uses a **TensorFlow Lite** model (COCO SSD MobileNet) to perform real-time object detection from a live webcam feed.

- Loads `detect.tflite` model and `labelmap.txt` (80 COCO classes)
- Runs inference on every video frame at configurable resolution (default: 640×480)
- Draws bounding boxes and confidence labels on the frame
- Announces all detected objects aloud using **Google TTS (gTTS)**
- Supports **Coral Edge TPU** acceleration for faster inference on edge devices
- Uses a threaded `VideoStream` class for high-FPS capture

**Detected object classes include:** person, car, bicycle, chair, dog, cat, bottle, laptop, phone, and 70+ more COCO objects.

**CLI Usage:**
```bash
python objects.py \
  --modeldir Sample_TFLite_model \
  --threshold 0.5 \
  --resolution 640x480 \
  [--edgetpu]
```

---

### 2. `ITS.py` — Image Text Scanner (OCR Reader)

Captures a live video frame, performs **Optical Character Recognition (OCR)** using Tesseract, and reads the extracted text aloud.

- Live webcam preview; press `q` to capture the current frame
- Pre-processes the image: grayscale → OTSU thresholding → morphological dilation
- Detects text regions using contour detection
- Extracts text from each region with **pytesseract**
- Reads the full extracted text aloud using gTTS

**Use case:** Reading labels, signs, menus, medicine packaging, and printed documents.

> ⚠️ Commented-out GPIO code indicates this was designed for a **Raspberry Pi** physical button trigger.

---

### 3. `STS.py` — Sign Language Translator

Recognizes hand signs in real-time using **MediaPipe** hand landmark detection and a trained **SVM classifier**.

- Detects hand landmarks (21 keypoints × 3 coordinates = 63 features) via MediaPipe
- Feeds landmarks into a pre-trained SVM model (`one_hand.pkl`)
- Predicts the corresponding sign language gesture/letter
- Announces the recognized sign aloud using gTTS
- Displays the prediction overlaid on the video feed alongside a reference demo image

**Use case:** Assisting hearing-impaired individuals communicate, or helping bystanders understand sign language users.

---

### 4. `ESTT.py` — Emergency Speech Translator

Continuously records 5-second audio clips, performs **speech recognition**, translates the content into multiple Indian languages, and plays back each translation.

- Records audio using **sounddevice** at 44.1kHz stereo
- Recognizes speech via **Google Speech Recognition API**
- Translates recognized text into:
  - 🇮🇳 **Kannada** (`kn`)
  - 🇮🇳 **Hindi** (`hi`)
  - 🇮🇳 **Tamil** (`ta`)
- Plays back the original and all three translations via gTTS
- **Emergency keyword trigger:** saying `"emergency"` sends the user's live GPS coordinates to a configured Telegram contact via **Telepot bot**

**Use case:** Multi-lingual communication assistance and emergency location sharing for visually impaired travelers.

---

### 5. `KSTT.py` — Kannada Speech-to-Text

A focused speech recognition module that captures audio and transcribes spoken English words.

- Records 5-second audio clips in a continuous loop
- Transcribes speech using Google Speech Recognition
- Prints recognized text to the console

**Use case:** Lightweight speech input utility, testbed for extending to regional language recognition.

---

### 6. `TTS.py` — Text-to-Speech Utility

A simple interactive utility that converts typed text to spoken audio.

- Accepts text input from the terminal in a loop
- Converts to speech using **gTTS**
- Plays back audio via **pygame mixer**

**Use case:** Quick TTS testing, assistive typing-to-speech for non-verbal users.

---

## 🗂️ Project Structure

```
blind_spect/
│
├── objects.py                  # Real-time object detection + TTS
├── ITS.py                      # Image text scanner (OCR → TTS)
├── STS.py                      # Sign language recognition → TTS
├── ESTT.py                     # Speech recognition + translation + SOS
├── KSTT.py                     # Kannada/English speech-to-text
├── TTS.py                      # Standalone text-to-speech utility
│
├── Sample_TFLite_model/
│   ├── detect.tflite           # TensorFlow Lite object detection model
│   └── labelmap.txt            # COCO class labels (80 objects)
│
├── one_hand.pkl                # Pre-trained SVM model for sign language
├── demo.jpg                    # Reference sign language chart image
├── frame.png                   # Temp frame buffer for ITS module
├── input_audio.wav             # Temp audio buffer for speech modules
└── voice.mp3                   # Temp TTS audio output
```

---

## ⚙️ Installation

### Prerequisites

- Python 3.7+
- Webcam (USB or PiCamera)
- Microphone
- Internet connection (for Google TTS & Speech Recognition APIs)
- Tesseract OCR installed on the system

### Install Tesseract

```bash
# Ubuntu / Debian / Raspberry Pi OS
sudo apt-get install tesseract-ocr

# macOS
brew install tesseract
```

### Install Python Dependencies

```bash
pip install -r requirements.txt
```

**`requirements.txt`** (create this file):

```
tensorflow  # or tflite-runtime for Raspberry Pi
opencv-python
numpy
mediapipe
pytesseract
SpeechRecognition
sounddevice
gtts
pygame
mutagen
googletrans==4.0.0rc1
telepot
scikit-learn
pandas
```

> 💡 **For Raspberry Pi**, use `tflite-runtime` instead of full TensorFlow:
> ```bash
> pip install tflite-runtime
> ```

---

## 🚀 Usage

Run each module independently based on the assistive task needed:

```bash
# Real-time object detection with voice
python objects.py

# Read text from a captured image
python ITS.py

# Sign language recognition
python STS.py

# Speech translation + emergency SOS
python ESTT.py

# Speech-to-text only
python KSTT.py

# Text-to-speech test utility
python TTS.py
```

---

## 🆘 Emergency SOS Setup

The emergency feature in `ESTT.py` uses a **Telegram Bot** to send GPS coordinates.

To configure it for your own deployment:

1. Create a Telegram bot via [@BotFather](https://t.me/BotFather) and get your bot token
2. Find your Telegram user ID
3. Update these values in `ESTT.py`:

```python
bot1 = telepot.Bot("YOUR_BOT_TOKEN_HERE")
# ...
bot1.sendLocation('YOUR_TELEGRAM_USER_ID', latitude=YOUR_LAT, longitude=YOUR_LON)
```

> ⚠️ **Security Note:** Never commit real bot tokens or API keys to a public repository. Use environment variables or a `.env` file instead.

---

## 🤖 ML Models

### Object Detection — TensorFlow Lite (COCO SSD MobileNet)
- **Model:** `detect.tflite` — quantized MobileNet SSD trained on COCO dataset
- **Classes:** 80 object categories (people, vehicles, animals, furniture, food, electronics, etc.)
- **Input:** RGB image resized to model input dimensions
- **Output:** Bounding boxes, class indices, confidence scores

### Sign Language — SVM Classifier
- **Model:** `one_hand.pkl` — scikit-learn SVM trained on MediaPipe hand landmark features
- **Input:** 63 floating-point values (21 keypoints × x, y, z coordinates)
- **Output:** Predicted sign language gesture class

---

## 🍓 Raspberry Pi Deployment Notes

This project is specifically designed for **Raspberry Pi** edge deployment:

- The `VideoStream` class uses threaded OpenCV capture for improved FPS on low-power hardware
- Code includes commented-out **RPi.GPIO** sections for physical push-button triggers (e.g., capture a frame by pressing a button instead of keyboard)
- Use `tflite-runtime` instead of full TensorFlow to reduce memory and install time
- The `--edgetpu` flag in `objects.py` supports **Coral USB Accelerator** for faster inference

---

## 🔮 Future Improvements

- [ ] Unified launcher script to select mode via voice command
- [ ] Offline TTS fallback using `pyttsx3` (no internet required)
- [ ] Replace hardcoded GPS with live location using `gpsd` or phone tethering
- [ ] Train SVM on a larger, more diverse sign language dataset
- [ ] Add currency note detection module
- [ ] Mobile companion app for caregiver alerts
- [ ] Wake-word activation (e.g., "Hey BlindSpect")
- [ ] Multi-language OCR support for regional scripts

---

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 🙏 Acknowledgements

- [TensorFlow Lite Object Detection](https://www.tensorflow.org/lite/models/object_detection/overview)
- [MediaPipe Hands](https://mediapipe.dev/)
- [Google Text-to-Speech (gTTS)](https://gtts.readthedocs.io/)
- [Google Speech Recognition API](https://cloud.google.com/speech-to-text)
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract)
- [Adrian Rosebrock / PyImageSearch](https://www.pyimagesearch.com/) — threaded VideoStream implementation

---

*Built with ❤️ to make the world more accessible.*
