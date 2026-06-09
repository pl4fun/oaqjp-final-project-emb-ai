# Emotion Detector

Final project for the IBM course **Developing AI Applications with Python and Flask**.

This project is an AI-based web application that performs **emotion detection** on
text using the **Watson NLP** library (EmotionPredict). Given a statement, it returns
the scores for *anger, disgust, fear, joy* and *sadness*, along with the
**dominant emotion**, and exposes the functionality through a Flask web interface.

## Project structure

```
EmotionDetection/            Emotion detection package
├── __init__.py
└── emotion_detection.py     emotion_detector() using Watson NLP EmotionPredict
templates/index.html         Web interface
static/mywebscript.js        Client-side script
server.py                    Flask web server (deployment)
test_emotion_detection.py    Unit tests
```

## Features

- Emotion detection using the Watson NLP `emotion_aggregated-workflow_lang_en_stock` model
- Formatted output with all five emotion scores and the dominant emotion
- Packaged as the importable `EmotionDetection` Python package
- Unit tests covering all five dominant emotions
- Flask web deployment on `localhost:5000`
- Error handling for blank/invalid input (HTTP 400 → `Invalid text! Please try again!`)
- Static code analysis: PyLint score 10/10

## Usage

```bash
pip install requests flask
python server.py
```

Then open <http://localhost:5000>, enter a statement such as
*"I love this new technology"* and click **Run Sentiment Analysis**.

## Running the tests

```bash
python test_emotion_detection.py
```
