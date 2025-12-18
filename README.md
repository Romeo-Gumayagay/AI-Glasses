# 💥 Guide Me Glasses (GMG) 💥

[![Licence](https://img.shields.io/github/license/Romeo-Gumayagay/AI-Glasses?style=plastic)](https://github.com/Romeo-Gumayagay/AI-Glasses/blob/master/LICENSE)
[![Python](https://img.shields.io/badge/python-3.5.5+-yellow)](https://www.python.org/downloads/)

> Bring the future to your eyes 👓

An innovative AI-powered smart glasses system designed to help visually impaired individuals by providing real-time assistance through computer vision, natural language processing, and various AI APIs.

## 🎯 Project Overview

Guide Me Glasses (GMG) is a comprehensive assistive technology project that enables blind and visually impaired users to:
- **Read Text**: OCR (Optical Character Recognition) for reading text from images
- **Get Information**: Access Wikipedia, news, weather, and time information via voice commands
- **Identify People**: Face detection and recognition to identify known individuals
- **Describe Images**: Generate semantic descriptions of pictures using image captioning
- **Recognize Objects**: Barcode scanning, money detection, and hand sign recognition

## 🏗️ Prototype Architecture

![architecture](docs/architecture.png)

## 🔨 Materials

![matriels](docs/matriels.png)

## 📋 Features

### Core APIs

- **Face API**: Face detection and recognition with multiple algorithms
- **OCR API**: Text extraction from images using Tesseract and CTPN
- **Speech API**: Text-to-speech and speech-to-text conversion
- **Translate API**: Multi-language translation support
- **Info API**: Wikipedia, news, weather, and time information
- **Caption API**: Image description generation
- **Barcode API**: Barcode detection and reading
- **Money API**: Currency recognition
- **Hand Sign API**: Sign language recognition

## 🚀 Installation

### Prerequisites

- Python 3.5.5 or higher
- Required dependencies (see `requirement.txt`)

### Setup

**Windows:**
```bash
python setup_win.py
```

**Linux:**
```bash
python setup_linux.py
```

**Manual Installation:**
```bash
pip install -r requirement.txt
```

## 📝 Usage

Command options:
- `-t` : task
- `-m` : mode (opencv_haar, dlib_hog, dlib_cnn, mtcnn, mobilenet_ssd)
- `-i` : input object (image path or query)
- `-l` : language (en / fr)

### 1) Face Detection

```bash
python gmg.py -t face_detection -m opencv_haar -i image.png -l en
```

### 2) Face Recognition

**Recognize person:**
```bash
python gmg.py -t face_recognition -i image.png -l en
```

**Add person face to dataset:**
```bash
python gmg.py -t add_face -i image.png -l fr
```

**Initialize dataset with existing images:**
```bash
python gmg.py -t face_init
```

### 3) Wiki API

Get information about anything:
```bash
python gmg.py -t wiki -i obama -l fr
```

### 4) News API

**Get latest 10 articles from CNN:**
```bash
python gmg.py -t news_latest -l en
```

**Get specific article (1-10) from latest CNN articles:**
```bash
python gmg.py -t news_article -i 3 -l en
```

### 5) Weather API

Get weather description for a specified city:
```bash
python gmg.py -t weather -country canada -city vancouver -l en
```

### 6) Time API

**Get current date:**
```bash
python gmg.py -t date -l en
```

**Get current time:**
```bash
python gmg.py -t time -l en
```

### 7) OCR API

Read text from input image:
```bash
python gmg.py -t ocr -i image_path -l en
```

## 🛠️ Technologies Used

- **Computer Vision**: OpenCV, dlib, MTCNN, MobileNet SSD
- **OCR**: Tesseract, CTPN (Connectionist Text Proposal Network)
- **NLP**: Natural Language Processing for text understanding
- **Speech**: Text-to-Speech and Speech-to-Text engines
- **APIs**: Wikipedia, News, Weather, Translation services
- **Machine Learning**: Face recognition, object detection, image captioning

## 📚 Documentation Links

- [Free Computer Science Books](http://www.allitebooks.org/)
- [Natural Language Processing (NLP)](https://github.com/KhazriAchraf/Text_Classification)
- [Image Caption](https://github.com/tensorflow/models/tree/master/research/im2txt)
- [Face Recognition Library (dlib)](https://github.com/ageitgey/face_recognition)
- [Face Detection on Raspberry Pi](https://www.pyimagesearch.com/2018/06/25/raspberry-pi-face-recognition/)
- [Open Source ChatBot Library (Rasa)](https://rasa.com)

## 🎯 Use Cases

- **Accessibility**: Assist visually impaired users in daily tasks
- **Navigation**: Help identify objects, people, and text in the environment
- **Information Access**: Provide real-time access to news, weather, and general knowledge
- **Communication**: Enable interaction through voice commands and responses

## 🤝 Contributing

Contributions are welcome! This project aims to improve accessibility for visually impaired individuals.

## 📧 About This Project

This project is developed and maintained by **Romeo Gumayagay** as an innovative assistive technology solution.

For questions, suggestions, or contributions, feel free to reach out:
- **Email:** rcgj.777@gmail.com
- **GitHub:** [Romeo-Gumayagay](https://github.com/Romeo-Gumayagay)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**GuideMeGlasses** 👓 - Empowering visually impaired individuals through AI technology
