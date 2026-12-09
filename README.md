# AffectLearn: A Sentiment-Aware Adaptive STEM Tutor

AffectLearn is an AI tutor for STEM that adapts explanations, quizzes, and instructional tone to the learner's emotional state. It combines a LoRA-tuned language model, multimodal emotion recognition, and retrieval-augmented generation over OpenStax textbooks.

Presented at **ICCIS 2025**; in press. See [Publication](#-publication).

---

## ✨ Key Features

-   **LoRA-Tuned LLMs:** Lightweight, instruction-optimized TinyLLaMA model for STEM Q&A and explanations, fine-tuned on ~35K AllenAI ARC and SciQ question-answer pairs.
-   **Multimodal Emotion Recognition:** Real-time adaptation using text sentiment (RoBERTa), speech-to-text transcription (Whisper), and facial stress analysis from webcam feeds (FER2013-trained CNN).
-   **Retrieval-Augmented Generation (RAG):** Ensures factual and curriculum-aligned answers by retrieving relevant content from OpenStax textbooks indexed by FAISS.
-   **Dynamic Quiz & Explanation Generation:** Adapts quiz complexity and explanation style based on the user's detected emotional state (e.g., stress, confusion) and cognitive performance.
-   **Personalized Feedback Loop:** Learner sentiment and performance data are stored and analyzed to continuously tailor future interactions, creating an evolving learning environment.
-   **Lightweight & Deployable:** Designed to run efficiently on consumer-grade hardware, requiring as little as an 8GB GPU.

---

## 📂 Folder Structure

```
AffectLearn/
├── backend/
│   ├── ... (FastAPI server, model code, etc.)
├── frontend/
│   ├── docs/
│   │   ├── Screenshot_2025-07-20_094902.png    # Landing page screenshot
│   │   ├── Screenshot_2025-07-20_100551.png    # Chat and quiz interface screenshot
│   ├── ... (Next.js frontend code)
├── README.md
├── requirements.txt
├── ... (other project files)
```

---

## 📸 Screenshots

### Landing Page

![Landing Page](frontend/docs/AffectLearn.png)

### Chat and Quiz Interface

![Chat & Quiz](frontend/docs/Chat.png)

---

## 🚀 Getting Started

### Prerequisites

-   Python 3.11+
-   Node.js and npm
-   CUDA-capable GPU (NVIDIA RTX 4060 8GB or equivalent recommended)
-   Libraries: PyTorch, Hugging Face Transformers, FAISS, OpenAI Whisper
-   Frontend Framework: Next.js
-   Database: Supabase

### Backend Setup

```bash
# Navigate to the backend directory
cd backend

# Install required Python packages
pip install -r requirements.txt

# (Optional) Edit your environment/configuration files as needed

# Run the backend server
python main.py
```

### Frontend Setup

```bash
# Navigate to the frontend directory
cd frontend

# Install required Node packages
npm install

# Start the development server
npm run dev
```

---

## 🖥️ Usage

1.  Ensure both the backend and frontend servers are running.
2.  Open your browser and navigate to `http://localhost:3000`.
3.  Interact with the AI tutor using the chat interface. You can provide input via text, voice, or enable your webcam for facial stress detection.
4.  The system will provide explanations and generate quizzes tailored to your real-time emotional and cognitive state.
5.  View your sentiment trends and topic mastery on the analytics dashboard.

---

## ⚙️ How it Works

AffectLearn's architecture is designed for real-time, emotionally intelligent tutoring:

1.  **Input:** The user interacts with the system via text, voice, or webcam. Voice inputs are transcribed to text using OpenAI Whisper, and webcam feeds are analyzed for stress by a custom CNN.
2.  **Emotion Processing:** Text inputs (from chat or voice) are analyzed for sentiment using a RoBERTa model. These sentiment scores, along with stress levels from the webcam, create a multimodal emotional profile of the learner.
3.  **RAG & LLM Generation:** When a user asks a question, FAISS retrieves relevant passages from an indexed OpenStax textbook corpus. This context, along with the user's query and emotional state, is fed into a LoRA-tuned TinyLLaMA model, which generates a factually grounded and emotionally adaptive response.
4.  **Feedback Loop:** All interaction data, including sentiment scores, stress levels, and quiz performance, is stored in a Supabase backend. This data powers a feedback loop that personalizes subsequent interactions, making the system progressively more attuned to the individual learner.
5.  **Output:** The generated explanation or quiz is displayed on the Next.js frontend, which also includes an analytics dashboard for tracking learning progress and emotional trends.

---

## 📊 Results

Reported in the paper:

| Component | Result |
| --- | --- |
| Fine-tuning | LoRA on TinyLLaMA, ~35K ARC/SciQ pairs, single 8 GB GPU |
| Retrieval | FAISS over OpenStax textbooks |
| Text sentiment | RoBERTa, 88.6% accuracy (CMU-MOSEI) |
| Facial affect | CNN, 75.4% accuracy (FER2013) |
| Generated explanations | BLEU 0.451, ROUGE-L 0.772, Flesch reading ease 71.1 |
| User study | 12 students, 85.2% approval |

---

## 📜 Publication

If you use this project in your research, please cite:

K. Padala, R. Thota, P. T. S. Sathwik, S. Surendran. **"AffectLearn: A Sentiment-Aware Adaptive STEM Tutor with LoRA-Tuned Instructional LLMs and Multimodal Emotion Feedback."** ICCIS 2025. Presented; in press.

```bibtex
@inproceedings{padala2025affectlearn,
  author    = {Padala, Kowshik and Thota, R. and Sathwik, P. T. S. and Surendran, S.},
  title     = {AffectLearn: A Sentiment-Aware Adaptive STEM Tutor with LoRA-Tuned Instructional LLMs and Multimodal Emotion Feedback},
  booktitle = {ICCIS 2025},
  year      = {2025},
  note      = {In press}
}
```

---

## ⚖️ License

The **code** is released under the MIT License (see [LICENSE](LICENSE)).

### Third-party data & models

The MIT licence does not cover the following:

| Item | Source | Licence |
| --- | --- | --- |
| LoRA adapter weights (`backend/model/lora-tinyllama-stem-10k/`) | Fine-tuned from TinyLlama on ARC and SciQ | **Non-commercial research use only**, because SciQ is CC BY-NC 3.0 |
| Base model | [TinyLlama](https://github.com/jzhang38/TinyLlama) | Apache-2.0 |
| ARC | Allen Institute for AI | CC BY-SA 4.0 |
| SciQ | Allen Institute for AI | CC BY-NC 3.0 |
| Retrieval corpus | [OpenStax](https://openstax.org) textbooks | CC BY 4.0 (attribution: OpenStax, Rice University) |
| Facial-affect training data | FER2013 (ICML 2013 challenge) | No explicit licence; research use |
| Text-sentiment evaluation data | CMU-MOSEI | Research use; see the dataset terms |

---

## 📧 Contact

For questions, feedback, or collaborations, please contact the authors at:
`{am.en.u4cse22245, am.en.u4cse22257, am.en.u4cse22271}@am.students.amrita.edu` or `simi@am.amrita.edu`.
