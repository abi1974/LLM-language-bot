# 🌍 Language Learning Chatbot

An **AI-powered conversational agent** designed to make language learning engaging, interactive, and effective. This chatbot simulates real-world scenarios, corrects mistakes in real time, and provides personalized feedback so that users can learn faster and with confidence.

---

## 🚀 Project Overview

The **Language Learning Chatbot** is built to:

* Enable **interactive conversations** in 100+ languages.
* Provide **grammar correction** and instant feedback.
* Store mistakes and chat history for **personalized review**.
* Offer **scenario-based conversations** (restaurant, airport, meeting, etc.).
* Deliver a clean, user-friendly **Gradio interface**.

---

## 🎯 Goals

* 🗣️ Make practicing a new language feel like chatting with a friend.
* 🔄 Correct mistakes dynamically and explain grammar issues.
* 📖 Keep a history of chats for reflection and progress tracking.
* 🛠️ Provide a flexible system that supports multiple languages and levels.

---

## 🏗️ System Architecture

### 🔹 User Interface

* Built with **Gradio** → dropdowns for languages, proficiency, and scenarios.
* Simple controls: Start Conversation, Send, Review Mistakes, and View History.

### 🔹 AI Processing Layer

* **Google Gemini AI** for:

  * Natural language understanding & generation.
  * Real-time translation.
  * Grammar analysis.

### 🔹 Database Layer

* **SQLite** database stores:

  * ❌ User mistakes (with corrections + feedback).
  * 💬 Chat history for later review.

### 🔹 Business Logic Layer

* Manages conversation flow, error detection, corrections, and scenario setup.

---

## 🛠️ Technologies Used

* **Python** → Core programming language.
* **Google Gemini AI API** → NLP, translation, and feedback.
* **SQLite** → Storing mistakes & chat history.
* **Gradio** → Frontend for chatbot interaction.

---

## 📂 Key Features

* 🌐 **Multi-language Support** – Practice 100+ spoken languages.
* 🎭 **Scenario-based Learning** – Choose from real-world situations.
* ✍️ **Mistake Tracking** – Detects grammar issues and stores corrections.
* 📜 **History Review** – Retrieve past chats for reflection.
* 🧠 **Adaptive Feedback** – Feedback tailored to mistakes and level.

---

## 📋 How to Use

1. Select your **known language** and **target language**.
2. Choose your **proficiency level** (Beginner/Intermediate/Advanced).
3. Pick a **scenario** (e.g., ordering coffee at a café).
4. Start chatting → The bot responds, corrects mistakes, and provides feedback.
5. Use **Review Mistakes** and **View History** for progress insights.

---

## 🧩 Core Functions

* `init_db()` → Initialize SQLite database.
* `start_conversation()` → Begin a scenario-based dialogue.
* `translate_to_target()` → Translate between known and target languages.
* `analyze_input()` → Detect grammar issues and suggest corrections.
* `chat_with_bot()` → Handle conversation flow.
* `save_mistake()` / `review_mistakes()` → Store & view language errors.
* `save_chat()` / `view_history()` → Record & review past chats.

---

## 🎨 User Interface

* Dropdowns: Language selection, proficiency, scenario.
* Textbox: User input.
* Buttons: Start, Send, Review Mistakes, See History.
* Responsive, minimal, and user-friendly.

---

## 🔮 Future Enhancements

* 🎤 Speech recognition & voice synthesis.
* 📊 Adaptive learning paths.
* 📈 Visual dashboards for progress tracking.
* 🌐 Cloud deployment with real-time multi-user support.

---

## 👨‍💻 Author

Developed with passion for making **language learning fun, practical, and AI-driven**.

✨ *"Every conversation is a step closer to fluency."*
