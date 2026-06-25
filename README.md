# ML Studio

## Unified AI & Machine Learning Platform

ML Studio is a comprehensive AI platform that brings together Machine Learning, Deep Learning, Natural Language Processing, Computer Vision, Speech Processing, and Data Mining into a single web-based application. The system allows users to upload data, run AI models, and visualize results through an interactive dashboard.

### Features

- Unified dashboard for multiple AI workflows
- End-to-end machine learning model execution
- Real-time prediction and result visualization
- Modular architecture for easy scalability
- Support for Computer Vision, NLP, Audio Processing, and Data Mining tasks

### Implemented Modules

#### Machine Learning

- K-Means Clustering
- DBSCAN Clustering

#### Computer Vision

- CNN-based Image Classification

#### Natural Language Processing

- GPT-2 Text Generation
- English to Urdu Translation
- Named Entity Recognition (NER)

#### Speech Processing

- Voice Sentiment Analysis
- Voice Question Answering

#### Data Mining

- Apriori Association Rule Mining

### Technology Stack

**Frontend**

- HTML5
- CSS3
- JavaScript
- Jinja2

**Backend**

- Flask
- Python

**AI & Machine Learning**

- Scikit-Learn
- TensorFlow
- PyTorch
- Hugging Face Transformers
- Pandas
- NumPy
- Mlxtend

### System Architecture

The platform follows a modular architecture where each AI domain is implemented as an independent module connected through a centralized Flask application. Users can upload inputs, execute models, and receive predictions through a unified interface.

### Project Structure

```text
ML_Studio/
├── app.py
├── models/
├── cnn_datasets/
├── transformer_text_generation/
├── static/
├── templates/
├── Screenshots/
└── README.md
```

### Installation

```bash
git clone https://github.com/your-username/ML_Studio.git
cd ML_Studio
pip install -r requirements.txt
python app.py
```

### Results

- Integrated 9 AI and Machine Learning modules in a single platform.
- Developed a production-style Flask application for model deployment and inference.
- Implemented NLP, Computer Vision, Speech Processing, and Data Mining pipelines.
- Designed a scalable architecture suitable for future MLOps integration.

### Future Enhancements

- User Authentication
- Docker Deployment
- Cloud Integration
- Model Retraining via UI
- MLOps Pipeline
- Performance Monitoring
- Real-Time Analytics Dashboard

### Author

Muhammad Arham Bhatti

BS Software Engineering Student | Machine Learning & AI Enthusiast
