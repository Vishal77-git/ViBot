# 🤖 ViBot – AI-Powered Desktop Voice Assistant

<p>
  <img src="assets/logo.png" alt="ViBot Logo" width="180">
</p>

An intelligent desktop voice assistant built with Python, powered by OpenAI.

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Demo](#-demo)
- [Project Structure](#-project-structure)
- [Requirements](#-requirements)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Running the Project](#-running-the-project)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [License](#-license)

---

# 📌 Overview

**ViBot** is an AI-powered desktop assistant developed in **Python** that combines voice recognition, speech synthesis, and OpenAI's language models into a clean desktop application.

Users can interact naturally using either **voice** or **text**, making conversations feel intuitive and hands-free.

---

# ✨ Features

- 🎤 Voice Recognition
- 🤖 AI Conversations powered by OpenAI
- 🔊 Text-to-Speech Responses
- 💬 Chat Interface using Tkinter
- ⚡ Fast Desktop Application
- 🧵 Multi-threaded Voice Processing
- 🔔 Windows Notification Sounds
- 🖥️ Simple & Lightweight GUI
- 🪟 Native Windows Support

---

# 📷 Demo

<p>
  <img src="assets/app_screenshot.png" alt="App Screenshot">
</p>

---

# 📂 Project Structure

```
ViBot/
│
├── assets/
│   ├── logo.png
│   └── app_screenshot.png
│
├── vibot.py
├── requirements.txt
├── README.md
└── LICENSE
```

---

# 💻 Requirements

## Operating System

- Windows 10 or newer (Recommended)

## Python

- Python **3.10**
- Python **3.11**

> Python **3.12** may cause compatibility issues with SpeechRecognition.

Verify your version:

```bash
python --version
```

---

# 📦 Installation

## 1. Clone the Repository

```bash
git clone https://github.com/Vishal77-git/ViBot
cd ViBot
```

---

## Option A — Install All Dependencies (Recommended)

Install everything at once using the provided `requirements.txt`:

```bash
pip install -r requirements.txt
```

---

## Option B — Install Dependencies Individually

If you prefer to install packages one by one:

```bash
pip install openai
pip install pyttsx3
pip install SpeechRecognition
```

### Install PyAudio (Windows)

PyAudio usually cannot be installed directly using pip.

1. Check your Python version:

```bash
python --version
```

2. Download the matching wheel file from:

https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyaudio

Example:

```
PyAudio-0.2.14-cp311-cp311-win_amd64.whl
```

3. Install it:

```bash
pip install PyAudio-0.2.14-cp311-cp311-win_amd64.whl
```

---

## Tkinter

- **Windows/macOS:** Already included with Python.
- **Linux:**

```bash
sudo apt install python3-tk
```

---

# ⚙ Configuration

Inside `vibot.py` locate:

```python
openai_api_key = "YOUR_API_KEY"
```

Replace it with your own API key.

Example:

```python
openai_api_key = "sk-xxxxxxxxxxxxxxxxxxxx"
```

---

# ▶ Running the Project

Run:

```bash
python vibot.py
```

The application will launch automatically.

---

# 🛠 Troubleshooting

## ModuleNotFoundError

Install the missing package.

```bash
pip install <package-name>
```

---

## Speech Recognition Doesn't Work

- Check microphone permissions
- Verify PyAudio installation
- Ensure your microphone is connected

---

## OpenAI API Errors

Verify:

- API key is correct
- Internet connection is active
- Your OpenAI account has available API credits

---

## Tkinter Errors

Reinstall Python and ensure **Tk/Tcl** is selected during installation.

---

# 🤝 Contributing

Contributions are always welcome!

1. Fork the repository

2. Create your feature branch

```bash
git checkout -b feature/NewFeature
```

3. Commit your changes

```bash
git commit -m "Add New Feature"
```

4. Push the branch

```bash
git push origin feature/NewFeature
```

5. Open a Pull Request

---

# 📜 License

This project is licensed under the **MIT License**.

---

# ⭐ Support

If you found this project useful:

⭐ Star the repository

🐛 Report issues

💡 Suggest new features

---

# 👨‍💻 Author

**Vishal Karthikeyan K**

GitHub: **https://github.com/vishal77-git**

LinkedIn: **https://linkedin.com/in/vishal-karthikeyan-k**

---

Made with ❤️<br>
using Python and OpenAI
