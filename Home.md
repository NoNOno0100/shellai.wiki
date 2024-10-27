Here's the English version of the welcome guide for your ShellAI project:

---

### Welcome to the ShellAI Wiki! 🐚🤖

Welcome to the ShellAI Wiki! 🐚🤖 Here, you'll find a comprehensive, step-by-step guide on how to use ShellAI, an interactive and powerful tool for managing and interacting with OpenAI chat models. This guide includes installation, usage, maintenance, and extensions to ensure a smooth and seamless experience.

---

## 🏁 Table of Contents

1. [Introduction](#-introduction)
2. [Prerequisites](#-prerequisites)
3. [Installation Guide](#-installation-guide)
4. [Configuration](#-configuration)
    - [Setting Up Environment Variables](#setting-up-environment-variables)
5. [Main Features](#-main-features)
    - [Natural Conversation Mode](#natural-conversation-mode)
    - [Advanced Search](#advanced-search)
    - [History Management](#history-management)
    - [Utility Functions](#utility-functions)
6. [Usage Instructions](#-usage-instructions)
7. [Detailed Code Structure](#-detailed-code-structure)
8. [Troubleshooting & FAQs](#-troubleshooting--faqs)
9. [Contributing](#-contributing)
10. [License](#-license)

---

## 📖 Introduction

ShellAI is a command-line tool designed to make interacting with OpenAI's language models simple and efficient. Whether you want to chat with the AI, manage your chat history, perform advanced searches in past conversations, or handle maintenance tasks like compressing history or cleaning up cache files, ShellAI is here to help!

---

## 🔧 Prerequisites

Before getting started, make sure you have the following:

- **Python 3.7 or higher** 🐍
- **An OpenAI account with a valid API key** 🔑
- **Access to a terminal or command line** 💻

---

## 🛠️ Installation Guide

### Step 1: Clone the Repository 📂

First, clone the repository:

```bash
git clone https://github.com/your-username/shellai.git
cd shellai
```

### Step 2: Install Required Packages 📦

Run the following command to install all the necessary packages:

```bash
pip install -r requirements.txt
```

### Step 3: Set Up Configuration 🗝️

#### Create a `.env` File:

Create a file named `.env` in the root directory of the project and add your OpenAI API key:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

📌 **Note:** Make sure the `.env` file is added to `.gitignore` to prevent sensitive information from being exposed.

---

## 🗂️ Configuration

### Setting Up Environment Variables 🌐

- Ensure the `.env` file is properly configured with the `OPENAI_API_KEY` variable.
- Verify that your code loads these variables using:

  ```python
  from dotenv import load_dotenv
  load_dotenv()
  openai.api_key = os.getenv("OPENAI_API_KEY")
  ```

---

## 🌟 Main Features

### Natural Conversation Mode 🗣️

ShellAI allows you to engage in natural conversations with OpenAI's language models. You can freely converse, and the tool will connect to the API to provide real-time responses.

**How to Use:**
1. Choose option `1` from the main menu.
2. Type your message to chat with the AI.
3. Type `exit` to end the session and save the conversation.

### Advanced Search 🔍

ShellAI offers advanced search capabilities in your chat history, making it easy to find previous messages with specific keywords.

**How to Use:**
1. Choose option `3` from the main menu.
2. Enter a search term, and the results will be displayed with highlights.

### History Management 📜

Want to revisit past conversations? ShellAI makes it easy to view, edit, and rename saved chats.

**How to Use:**
1. Choose option `2` from the main menu.
2. Select a chat number to view or edit.
3. Change the title and save the update.

### Utility Functions 🛠️

- **Compress History File:** Compress the history file to save disk space.
- **Clean Cache:** Clean the cache file to free up unnecessary storage.

---

## 🚀 Usage Instructions

### Running the Program

To start the program, run:

```bash
python script.py
```

You will be presented with the following main menu:

```plaintext
Main Menu:
1. Natural Conversation Mode
2. View and Edit History
3. Advanced Search in History
4. Compress History File
5. Clean Cache
6. Exit
Choose an option (1 to 6):
```

---

## 🏗️ Detailed Code Structure

```
shellai/
│
├── script.py              # Main script file containing core logic.
├── .env                   # Environment file for storing the API key.
├── requirements.txt       # List of required Python packages.
├── history.jsonl          # Stores all saved conversations.
└── conversation_cache.json # Temporary cache file.
```

### Explanation:
- **`script.py`:** Contains all functions for interacting with OpenAI and managing chat history.
- **`.env`:** Stores the API key securely.
- **`history.jsonl`:** JSON Lines format for easy appending and updating of chat data.
- **`conversation_cache.json`:** Temporary storage that can be cleaned up from the menu.

---

## 🧩 Troubleshooting & FAQs

### Common Issues

1. **No module named 'openai':**
   - Make sure you've installed all packages with:
     ```bash
     pip install -r requirements.txt
     ```

2. **OpenAI API key not set:**
   - Check that you've properly configured the `.env` file with your API key.

### FAQ

- **How can I change the title of a saved conversation?**
  - Select option `2` from the main menu, then choose a chat number to view and edit.

---

## 🤝 Contributing

We welcome contributions and improvements of all kinds. Open an issue or submit a pull request to discuss and add changes.

### How to Contribute:
1. **Fork the Repository**
2. **Create a Branch:** `git checkout -b feature/YourFeature`
3. **Commit Your Changes:** `git commit -m 'Add your message'`
4. **Push to the Branch:** `git push origin feature/YourFeature`
5. **Open a Pull Request**

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for more details.

---

We hope you enjoy using ShellAI and wish you success! 🎉🚀

For questions or support, you can contact Joseph Elyashar at [Jelyashar@gmail.com](mailto:Jelyashar@gmail.com).
