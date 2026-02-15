# HarmonAI

HarmonAI is a full-stack AI application developed as a team project in the university course *Software Engineering for Data-Intensive AI Applications*.

The system performs chord analysis on uploaded audio files using a custom-built CRNN (Convolutional Recurrent Neural Network) model. Users upload an audio file, which is processed through an audio pipeline including source separation and feature extraction, and the system returns structured chord progressions aligned to musical bars.

The project combines machine learning, backend engineering, frontend development, and cloud-based deployment in a microservice architecture.

---

## Tech Stack

- **Frontend:** Vue.js  
- **Backend:** Django  
- **Machine Learning:** TensorFlow (CRNN), Librosa, Essentia  
- **Audio Processing:** Spleeter (source separation)  
- **Infrastructure:** Docker, Kubernetes, Google Cloud  
- **Database:** MongoDB  

---

## My Contributions

My main contributions included:

- Designing and implementing the Prediction Service (Django), handling audio uploads and orchestrating the full inference pipeline
- Integrating Spleeter for source separation (removing vocals and percussion to isolate harmonic content)
- Managing pretrained model downloads from cloud storage and executing CRNN-based chord predictions on user-uploaded audio
- Transforming raw model outputs into structured chord progressions
- Translating predictions into readable chords and visualizing guitar chord diagrams in the UI
- Backend–frontend integration to deliver prediction results to users

In addition, I authored major parts of the system documentation and design, including:

- Prediction pipeline architecture and visualization  
- Final prediction output formatting  
- Evaluation of prediction results  
- Performance optimizations under resource constraints  
- Copyright considerations  
- Responsible AI implementation  

This role involved end-to-end ownership of the prediction flow, from audio ingestion to user-facing chord visualization.

---

## Team

- Rebecka Åkerblom  
- Viktor Kolak  
- Muhamad Jawad Ahmad  
- Ibrahim Alzouby  
- Carl-Johan Ericsson  

---

## Responsible AI Considerations

HarmonAI was developed with attention to responsible AI principles:

- Uploaded audio files are not stored after prediction  
- Predictions are presented as guidance, not ground truth  
- The system explains that chords are AI-generated from chromagram features  
- Output is limited to chord bars (no lyrics) to reduce copyright risks  
- Model limitations are communicated in the user interface  

---

## Project Overview

HarmonAI demonstrates:

- End-to-end ML integration in a production-like environment  
- Audio signal preprocessing and model inference pipelines  
- Backend–frontend system integration  
- Cloud-based model storage and deployment  
- Microservice architecture with containerization  
