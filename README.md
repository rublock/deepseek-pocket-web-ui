# DeepSeek Web Chat (Django) - WIP

A lightweight, self-hosted web interface for chatting with **DeepSeek AI models**, built on **Django**. Designed for fast deployment, persistent server-side conversation history across devices, and easy integration with a Telegram bot for generating shareable chat links.

## ✨ Key Features

- **Native DeepSeek API Integration:** Powered by the official OpenAI-compatible SDK configured for DeepSeek endpoints (`deepseek-flash`, `deepseek-v4-pro`, etc.).
- **Cross-Device Chat History:** All conversations are stored in a server-side database (SQLite/PostgreSQL), allowing you to seamlessly continue your chats from desktop or mobile.
- **User Authentication:** Built-in registration, login, and session management to keep your chat history private.
- **Clean & Responsive UI:** Asynchronous messaging without page reloads using AJAX/Fetch.
- **Telegram-Ready Architecture:** Built to serve as a web backend for Telegram bots that generate unique, direct URLs to browser-based AI chat sessions.

## 🛠 Tech Stack

- **Backend:** Python 3.11+, Django
- **AI SDK:** OpenAI Python SDK (`>=1.0`) configured for DeepSeek API
- **Database:** SQLite (default for development) / PostgreSQL (production-ready)
- **Frontend:** HTML5, CSS3, JavaScript (AJAX)

## 🚀 Quick Start

### 1. Clone the repository
```bash
git clone git@github.com:rublock/deepseek-pocket-web-ui.git
cd deepseek-pocket-web-ui.git
```

### 2. Create and activate a virtual environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure DeepSeek API credentials
Create a `.local.yml` file in the project root (next to `manage.py`) based on `local.example.yml`:

```yaml
deepseek:
  api_key: "your-deepseek-api-key"
  base_url: "https://api.deepseek.com"
  model: "deepseek-flash"
```

### 5. Apply migrations and run the server
```bash
python manage.py migrate
python manage.py runserver
```

Open `http://127.0.0` in your browser, register an account, and start chatting.

## 🗺 Roadmap

- [x] DeepSeek API integration via YAML configuration
- [x] Persistent server-side message history & user authentication
- [ ] Multi-session sidebar with individual conversation threads (`/chat/<uuid>/`)
- [ ] Rich Markdown rendering & syntax highlighting with one-click code copy
- [ ] Telegram bot integration for instant chat link generation

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
