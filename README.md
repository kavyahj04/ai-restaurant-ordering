# 🍽️ AI Restaurant — Smart Online Ordering Assistant

An AI-powered restaurant ordering system where users can browse the menu, place orders through a conversational chat interface, and get AI-generated dish images and audio descriptions for an immersive dining experience.

---

## ✨ Features

- 💬 **Conversational Ordering** — Chat naturally to browse the menu and place orders
- 🔧 **Tool Calling** — AI queries a real SQLite database for dish info and prices
- 🖼️ **AI-Generated Images** — Confirms your order with a beautiful AI-generated image of your meal
- 🔊 **Audio Responses** — Every AI reply is spoken aloud using text-to-speech
- 🧾 **Live Order Tracker** — Tracks your current order in real time, updates on add/remove
- ✅ **Confirm Button** — Lock in your order with one click, no going back!
- 🌐 **Shareable Link** — Accessible from any device via Gradio's public share link

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| AI Model | OpenAI `gpt-4.1-mini` |
| Image Generation | OpenAI `gpt-image-1` |
| Text to Speech | OpenAI `gpt-4o-mini-tts` |
| Database | SQLite (`Menu.db`) |
| UI | Gradio Blocks |
| Language | Python 3.12 |

---

## 📁 Project Structure

```
ai-restaurant/
│
├── model.ipynb       # Main notebook with all logic
├── Menu.db           # SQLite database with menu items
├── .env              # Your OpenAI API key
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/your-username/ai-restaurant.git
cd ai-restaurant
```

### 2. Install dependencies
```bash
pip install openai gradio python-dotenv pillow
```

### 3. Set up your API key
Create a `.env` file:
```
OPENAI_API_KEY=sk-your-key-here
```

### 4. Run the notebook
Open `model.ipynb` in Jupyter and run all cells top to bottom.

---

## 🗃️ Database Schema

```sql
CREATE TABLE menu (
    name        TEXT PRIMARY KEY,
    category    TEXT,
    description TEXT,
    price       REAL
)
```

**Categories:** Starters, Salads, Soups, Sandwiches, Burgers, Drinks

---

## 🤖 How It Works

```
User types message
        ↓
AI decides if it needs to call a tool
        ↓
Tool 1: get_item_from_category → fetches dish names from DB
Tool 2: get_details            → fetches description + price from DB
        ↓
AI responds with real data + speaks it aloud
        ↓
Live order tracker updates sidebar
        ↓
User clicks Confirm → AI generates image of full order
```

---

## 🔒 Access

The app is password protected by default:

Change in the `ui.launch()` call inside the notebook.

---

## 📌 Notes

- Image generation costs ~$0.02–0.08 per image, use the Confirm button wisely!
- The share link from `share=True` lasts up to 1 week
- For permanent hosting, deploy to [Hugging Face Spaces](https://huggingface.co/spaces)