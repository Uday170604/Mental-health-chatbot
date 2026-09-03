# 🧠 Mental Health Chatbot

An AI-powered mental health support chatbot that uses the **Gemini API** to hold empathetic, supportive conversations, with **GAD-7** and **PHQ-9** based screening to help gauge a user's anxiety and depression levels. Built and run in **Google Colab**.

## Overview

This project explores how conversational AI can make basic mental health screening and support more approachable. It combines a generative chatbot (powered by Google's Gemini API) with two clinically recognized self-assessment tools:

- **GAD-7** (Generalized Anxiety Disorder 7-item scale) - screens for anxiety severity
- **PHQ-9** (Patient Health Questionnaire 9-item scale) - screens for depression severity

The chatbot interacts with the user conversationally, gathers responses to the screening questions, scores them, and offers supportive, context-aware responses based on the results.

> ⚠️ **Disclaimer:** This is an educational/college project, not a diagnostic or clinical tool. It is not a substitute for professional mental health advice. If you or someone you know is struggling, please reach out to a licensed mental health professional or a crisis helpline.

## Features

- 💬 Conversational interface powered by the Gemini API
- 📋 Standardized GAD-7 and PHQ-9 screening built into the conversation flow
- 🧾 Automatic scoring and interpretation of screening results
- 🤝 Empathetic, supportive responses tailored to user input
- 📓 Runs entirely in a single Google Colab notebook — no local setup required

## Tech Stack

- **Language:** Python
- **AI Model:** Google Gemini API
- **Environment:** Google Colab (Jupyter Notebook)
- **Techniques:** NLP, prompt engineering, conversational scoring logic

## How It Works

1. The notebook initializes a connection to the Gemini API.
2. The chatbot greets the user and begins a natural conversation.
3. At appropriate points, it asks the GAD-7 and PHQ-9 questions.
4. Responses are scored according to the standard GAD-7/PHQ-9 scales.
5. Based on the score, the chatbot shares supportive feedback and general guidance.

## Getting Started

1. Open `Health_chatbot.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Add your Gemini API key where indicated in the notebook (e.g., as a Colab secret or environment variable — avoid hardcoding it).
3. Run all cells in order.
4. Interact with the chatbot in the notebook's output cell.

## Project Structure

```
Mental-health-chatbot/
├── Health_chatbot.ipynb   # Main notebook: chatbot logic, screening, scoring
└── README.md
```

## Future Improvements

- Add a simple web-based UI (e.g., Streamlit) instead of running only in a notebook
- Store screening history for tracking progress over time
- Expand supported screening tools (e.g., stress or wellbeing scales)
- Add multilingual support
