# VIVA — Oral Exam Practice Prototype (02492)

**VIVA** is a single-file, voice-first web application designed to help master's students practise for the individual oral exam in the DTU course **02492: Digital Learning Technology and Entrepreneurship**. 

Built around authentic course materials and Kahoot review statements, VIVA simulates a real oral examination with timed questions, live AI-generated follow-ups connected to the student's own group report, and structured, non-graded rubric feedback.
Live link: https://sabbir2840.github.io/viva-oral-exam-practice/
---

## ✨ Key Features

### 🎓 Student Mode
* **Timed Oral Exam Simulation:** Configurable question count and session timer (default: 10 questions in 10 minutes).
* **Voice-First Interaction:** Uses browser Text-to-Speech (TTS) to read questions aloud and Speech-to-Text (STT) for live voice transcription, with seamless fallback to typing.
* **Group Report Integration:** Students can upload (`.pdf`, `.docx`, `.txt`, `.md`) or paste their group report to receive tailored follow-up questions linking their project decisions to course theory.
* **Live Follow-Ups:** Mimics a real examiner by dynamically asking *why* or *how* concepts apply using course literature or the student's report.
* **Criteria-Based Feedback (No Grades):** Evaluates answers against a 3-point rubric (*Strong*, *Partly*, *To practise*) and includes an interactive post-exam chat to ask the examiner follow-up questions about the feedback.
* **Privacy-First:** Student reports and answers remain strictly in the browser session and are sent only to DTU's CampusAI service during active evaluation.

### 👩‍🏫 Teacher Mode
* **Class Overview Dashboard:** Displays anonymous, aggregated performance across course topics.
* **Editable Question Bank:** Comes pre-loaded with 200 questions across 10 course topics, supporting inline editing, custom topics, and CSV import.
* **Course Material Management:** Allows teachers to upload lecture slides or notes (`.pdf`, `.txt`, `.md`) to ground AI follow-ups and feedback.
* **Rubric & Session Settings:** Customisable rubric definitions, question counts, time limits, and extra report-specific questions.
* **Standalone Course Export:** Exports a self-contained `.html` file (`VIVA_02492_practice.html`) embedding the teacher's updated question bank, rubric, and course materials for easy distribution to students.

---

## 🚀 Getting Started

### Option 1: Open Locally
Because VIVA is built as a single self-contained HTML file with no build step or backend server required:
1. Download `index.html` (formerly `Prototype Final.html`).
2. Open it directly in a modern web browser (**Google Chrome** or **Microsoft Edge** is recommended for full voice recognition support).
3. Click **Sign in with DTU** to authenticate via CampusAI.

### Option 2: Host on GitHub Pages
1. Ensure the main HTML file in this repository is named `index.html`.
2. Go to **Settings → Pages** in your GitHub repository.
3. Under **Build and deployment**, select the `main` branch and `/ (root)` folder, then click **Save**.
4. Access the live prototype at `https://<your-username>.github.io/<repository-name>/`.

---

## 🛠️ Technical Overview

* **Architecture:** Single-file HTML5 / CSS3 / Vanilla JavaScript (`index.html`).
* **AI Backend:** Integrates with [DTU CampusAI](https://auth.campusai.compute.dtu.dk/) (`chat:think` model) for dynamic follow-up generation, rubric evaluation, and post-session coaching.
* **Client-Side Parsing & Voice:**
  * [`PDF.js`](https://mozilla.github.io/pdf.js/) & [`JSZip`](https://stuk.github.io/jszip/) for in-browser extraction of `.pdf` and `.docx` reports.
  * Web Speech API (`SpeechRecognition` & `speechSynthesis`) for voice-first answering.
* **Persistence:** Uses `localStorage` and `sessionStorage` to store teacher configurations, weak-topic history, and active authentication tokens locally.

---

## 📄 Academic Disclaimer & AI Notice

This software is a functional prototype developed for DTU course **02492**. AI-generated feedback and follow-up questions are intended for formative practice only and may contain inaccuracies—always verify concepts against official course literature (e.g., Benyon, *Designing User Experience*, 2019). If you use VIVA while preparing your coursework, remember to declare AI usage according to DTU guidelines.
