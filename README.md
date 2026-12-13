# VoxLexi – AI-Based Dyslexia Screening System

VoxLexi is an AI-powered voice-based dyslexia screening platform designed to support the early identification of potential reading difficulties in children. It analyzes speech and reading patterns, including pronunciation, fluency, and phonological characteristics, using audio processing and machine learning techniques.

The platform aims to provide an accessible screening solution that can assist parents and educators in understanding potential dyslexia indicators and monitoring reading progress.

## Features

- Voice recording and audio-based reading assessment
- Age-appropriate reading activities using words, sentences, and passages
- Audio preprocessing and noise reduction
- Speech feature extraction using Librosa
- Machine learning-based dyslexia risk prediction using SVM
- Reading and speech pattern analysis
- Screening results and risk-level assessment
- User-friendly interface for managing screening activities
- Backend integration for processing and storing application data

## System Architecture

The system follows a modular architecture that connects the frontend, application server, audio-processing module, and machine learning model.

```mermaid
flowchart TD
    A[User: Student / Parent / Teacher] --> B[React Frontend]
    B --> C[Application Server]
    C --> D[Audio Input]
    D --> E[Audio Preprocessing]
    E --> F[Feature Extraction - Librosa]
    F --> G[SVM Classification Model]
    G --> H[Screening Result]
    H --> C
    C --> I[Database / Storage]
    I --> B
```

### Workflow

1. The user selects a reading activity.
2. The child reads the displayed words, sentences, or passages.
3. The application records the child's voice.
4. Audio preprocessing prepares the recording for analysis.
5. Librosa extracts relevant speech features.
6. The extracted features are passed to the trained SVM model.
7. The model generates a screening prediction.
8. The application displays the screening results.

## Tech Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, TypeScript, Vite, Tailwind CSS |
| Backend / Application Server | Node.js, Express.js |
| Machine Learning | Python, Scikit-learn, Support Vector Machine (SVM) |
| Audio Processing | Librosa, NumPy |
| Data Handling | Pandas |
| UI Components | Radix UI, Lucide React, Recharts |
| Development Tools | Git, GitHub, VS Code |

## Machine Learning Model

VoxLexi uses a Support Vector Machine (SVM) classifier to identify patterns associated with potential dyslexia indicators.

The machine learning pipeline includes:

- **Audio preprocessing:** Preparing audio recordings for analysis.
- **Feature extraction:** Using Librosa to extract relevant speech characteristics.
- **Feature scaling:** Applying a trained scaler to standardize extracted features.
- **Classification:** Using an SVM model to generate predictions.
- **Result generation:** Converting model predictions into screening results.

The model focuses on speech and phonological patterns relevant to reading assessment.

## Dataset

The project uses speech recordings from children performing structured reading activities.

The dataset is organized around:

- Different child age groups.
- Dyslexic and non-dyslexic speech samples.
- Word-reading activities.
- Sentence-reading activities.
- Paragraph-reading activities.
- Varying reading difficulty levels: Easy, Moderate, and Hard.

The collected recordings are processed to extract speech features, which are used for training and evaluating the machine learning model.

## Project Structure

```text
VoxLexi1/
│
├── backend-ai/          # Machine learning and audio processing
│
├── client/              # Frontend application
│
├── server/              # Backend application server
│
├── shared/              # Shared modules and utilities
│
├── patches/             # Dependency patches
│
├── package.json         # Project dependencies and scripts
├── package-lock.json
├── pnpm-lock.yaml
├── vite.config.ts
├── tsconfig.json
└── README.md
```

## How to Run the Project

### Prerequisites

- Node.js and npm
- Python 3.11
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/anushaaeldi959/VoxLexi1.git
cd VoxLexi1
```

### 2. Install Frontend and Application Dependencies

```bash
npm install
```

### 3. Start the Application

```bash
npm run dev
```

Open the local URL displayed in the terminal to access the application.

### 4. Machine Learning Module

The `backend-ai` module contains the Python-based audio-processing and machine learning components. Install its Python dependencies using the module's requirements file, if provided, and configure the model and scaler files before running the AI service.

## Disclaimer

VoxLexi is an educational screening-support tool and is not intended to provide a clinical diagnosis of dyslexia. Its results should be interpreted as preliminary screening indicators and not as a substitute for professional assessment.

## About

VoxLexi combines speech processing and machine learning to support early dyslexia screening through children's reading and voice patterns.
