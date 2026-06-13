# 🤖 Sarcasm Detector API

A containerized FastAPI service that detects sarcasm in text using the [`mrm8488/t5-base-finetuned-sarcasm-twitter`](https://huggingface.co/mrm8488/t5-base-finetuned-sarcasm-twitter) T5 model from HuggingFace. The project includes a training/serialization script, a Dockerized API, automated tests, and a GitHub Actions CI/CD pipeline.

---

## 📌 Features

- 🔍 Sarcasm classification (`derison` = sarcastic, `normal` = not sarcastic)
- 🚀 FastAPI app served via Uvicorn, fully Dockerized
- 🧪 Automated end-to-end test (`test_model.py`) that validates predictions
- 🔄 GitHub Actions pipeline: trains the model, builds the image, runs the container, and runs tests on every push to `main`

---

## 🧱 Project Structure

```
.
├── app/
│   ├── main.py              # FastAPI app exposing /predict
│   ├── model/                # Saved model (.pkl) — generated at build time
│   └── requirements.txt      # Python dependencies
├── train_model.py            # Downloads model/tokenizer and serializes to app/model/
├── test_model.py             # Sends a sample request and validates the response
├── Dockerfile                # Builds and serves the API
└── .github/workflows/
    └── docker-ci.yml          # CI/CD pipeline
```

---

## 🐳 Run with Docker

### 1. Build the image
```bash
docker build -t sarcasm-detector .
```
This installs dependencies and runs `train_model.py` during the build, which downloads the T5 model from HuggingFace (requires internet, may take several minutes).

### 2. Run the container
```bash
docker run -p 8000:8000 sarcasm-detector
```

### 3. Test the API
```bash
curl -X POST http://localhost:8000/predict \
     -H "Content-Type: application/json" \
     -d '{"text": "Oh fantastic, another meeting that could'"'"'ve been an email."}'
```

---

## 🖥️ Run locally without Docker

```bash
pip install -r app/requirements.txt
python train_model.py
uvicorn app.main:app --host 0.0.0.0 --port 8000 --app-dir .
```

> Note: run from the project root, not from inside `app/`, since model paths are relative to the root.

---

## 📄 API Reference

**POST** `/predict`

**Request:**
```json
{
  "text": "Oh fantastic, another Monday meeting that could've been an email."
}
```

**Response:**
```json
{
  "input": "Oh fantastic, another Monday meeting that could've been an email.",
  "prediction": {
    "sarcasm": "derison"
  }
}
```

- `"derison"` → sarcasm detected
- `"normal"` → no sarcasm detected

---

## ⚠️ Known Limitations

- The underlying model performs best on short, Twitter-style phrasing close to its fine-tuning data; it may misclassify longer or differently styled sentences as `"normal"`.
- `app/requirements.txt` pins versions loosely; if you hit dependency resolution issues, pin `transformers`, `torch`, and `sentencepiece` to tested versions.

---

## 🙏 Credits

- Model: [`mrm8488/t5-base-finetuned-sarcasm-twitter`](https://huggingface.co/mrm8488/t5-base-finetuned-sarcasm-twitter) by Manuel Romero
- Built with [FastAPI](https://fastapi.tiangolo.com/), [HuggingFace Transformers](https://github.com/huggingface/transformers), and Docker
