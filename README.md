# ⚡ LUBA AI — Голосовой AI Ассистент

> Интеллектуальный голосовой ассистент на базе LLM (Ollama/OpenAI), Python + React.
> Архитектура: модульная, плагинная, production-ready.

---

## 📁 Структура проекта

```
luba-ai/
├── core/
│   ├── brain.py            # 🧠 Главный оркестратор (LLM + плагины)
│   ├── memory.py           # 💾 Краткосрочная + долгосрочная память
│   └── plugin_manager.py   # 🔌 Авто-загрузка плагинов
├── plugins/
│   ├── system_plugin.py    # 🖥️ Управление ПК (сайты, скриншоты)
│   ├── weather_plugin.py   # ☁️ Погода (без ключа)
│   └── timer_plugin.py     # ⏰ Таймеры и напоминания
├── services/
│   ├── ollama_client.py    # 🤖 Клиент Ollama LLM
│   ├── voice.py            # 🎤 STT + TTS
│   └── logger.py           # 📋 Логирование
├── config/
│   └── settings.py         # ⚙️ Все настройки через .env
├── ui/
│   └── src/
│       ├── App.jsx         # ⚛️ React интерфейс
│       └── App.css         # 🎨 Стили
├── data/                   # 📂 База данных (создаётся автоматически)
├── logs/                   # 📂 Логи (создаётся автоматически)
├── api.py                  # 🚀 FastAPI сервер
├── requirements.txt
└── .env.example
```

---

## 🚀 Быстрый старт (5 шагов)

### Шаг 1 — Клонируй / распакуй проект
```bash
cd luba-ai
```

### Шаг 2 — Установи зависимости Python
```bash
# Создай виртуальное окружение (рекомендуется)
python -m venv venv

# Windows:
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate

# Установи пакеты
pip install -r requirements.txt
```

**Проблемы с PyAudio на Windows?**
```bash
pip install pipwin
pipwin install pyaudio
```

### Шаг 3 — Установи и запусти Ollama
```bash
# Скачай Ollama: https://ollama.com/download
# Затем скачай модель (выбери одну):
ollama pull mistral        # Рекомендуется (4GB, хороший баланс)
ollama pull llama3         # Мощнее (8GB)
ollama pull gemma3         # Быстрее (2GB)
ollama pull qwen2.5        # Хорош для русского

# Запусти сервер Ollama (в отдельном терминале):
ollama serve
```

### Шаг 4 — Настрой .env
```bash
# Скопируй шаблон:
cp .env.example .env

# Открой .env и проверь:
# OLLAMA_MODEL=mistral   ← должна совпадать с тем что ты скачал
```

### Шаг 5 — Запусти
```bash
# Терминал 1 — Backend:
uvicorn api:app --reload --host 0.0.0.0 --port 8000

# Терминал 2 — Frontend:
cd ui
npm install
npm run dev
```

Открой браузер: **http://localhost:5173**

API документация: **http://localhost:8000/docs**

---

## ⚙️ Настройка .env (что менять)

| Параметр | Значение | Описание |
|---|---|---|
| `OLLAMA_MODEL` | `mistral` | Модель LLM. Замени на то что скачал |
| `TTS_ENGINE` | `gtts` | Голос: `gtts` (онлайн), `silero` (офлайн), `elevenlabs` (живой) |
| `ELEVENLABS_API_KEY` | `ваш_ключ` | Ключ с [elevenlabs.io](https://elevenlabs.io) |
| `OPENAI_API_KEY` | `sk-...` | Если хочешь OpenAI вместо Ollama |
| `WAKE_WORD` | `люба` | Слово-пробуждение |

---

## 🔌 Как добавить свой плагин

Создай файл `plugins/мой_плагин.py`:

```python
from core.plugin_manager import BasePlugin

class МойПлагин(BasePlugin):
    name = "мой_плагин"          # Это имя LLM передаст в intent
    description = "Что делает"   # LLM читает это чтобы решить когда использовать
    examples = ["пример команды", "другой пример"]

    def run(self, params: dict) -> dict:
        # params — это JSON который LLM сгенерировал
        # supplement_response — добавится к ответу ассистента
        return {
            "result": "всё готово",
            "supplement_response": "Готово! Сделал что просили."
        }
```

Плагин загружается **автоматически** при следующем запуске. Никаких регистраций!

---

## 🧠 Архитектура (для диплома)

```
Голос/Текст → Voice STT → Brain.think()
                              │
                    ┌─────────▼──────────┐
                    │   OllamaClient     │  ← LLM (Mistral/LLaMA)
                    │   (JSON решение)   │
                    └─────────┬──────────┘
                              │
               ┌──────────────▼─────────────┐
               │        PluginManager       │
               │  system | weather | timer  │
               └──────────────┬─────────────┘
                              │
                    MemoryManager (SQLite)
                              │
                    Response → TTS → Голос
```

**Ключевые паттерны:**
- **Strategy Pattern** — плагины как взаимозаменяемые стратегии
- **Chain of Responsibility** — brain → плагин → память → голос
- **Repository Pattern** — MemoryManager абстрагирует хранилище

---

## 🎤 Голос

**STT (распознавание речи):**
- По умолчанию: Google Speech Recognition (онлайн, бесплатно)
- Лучше: Whisper от OpenAI (офлайн) — `pip install openai-whisper`

**TTS (синтез речи):**
- `gtts` — Google TTS, онлайн, бесплатно
- `silero` — офлайн, качественный русский голос
- `elevenlabs` — самый живой голос, нужен API ключ (бесплатный план есть)

---

## 🆉 ВАУ-функции (для защиты диплома)

### 1. Голосовое пробуждение
```python
# Запусти в фоне, ждёт слово "Люба":
python scripts/wake_word.py
```

### 2. Эмоциональный анализ ответов
Добавь в brain.py — LLM определяет тональность и адаптирует стиль ответа

### 3. Автоматические сценарии
```
"Доброе утро" → открыть новости + прогноз погоды + напомнить о встречах
```

### 4. Персонализация
Ассистент запоминает имя, предпочтения, повторяющиеся задачи

---

## 📊 Умные слова для диплома

- **Мультимодальный интерфейс** — текст + голос
- **Событийно-управляемая архитектура** (Event-driven)
- **Плагинная система расширений** (Plugin-based extensibility)
- **LLM-оркестрация** с динамическим выбором инструментов (Tool Calling)
- **Персистентная контекстная память** (Persistent contextual memory)
- **Потоковая обработка аудио** (Streaming audio pipeline)
- **REST API + WebSocket** для real-time взаимодействия

---

## 🐛 Частые проблемы

| Проблема | Решение |
|---|---|
| `Ollama не запущен` | Запусти `ollama serve` в отдельном терминале |
| `Модель не найдена` | Запусти `ollama pull mistral` |
| `PyAudio не ставится` | Windows: `pipwin install pyaudio` |
| `CORS ошибка в браузере` | Убедись что в `.env` указан правильный порт фронта |
| `Голос не работает` | Проверь `TTS_ENGINE=gtts` в `.env` |
| `JSON parse error` | Попробуй другую модель (mistral лучше всего парсит JSON) |

---

## 📞 API Эндпоинты

| Метод | URL | Описание |
|---|---|---|
| GET | `/health` | Статус системы |
| POST | `/chat` | Текстовый чат |
| POST | `/voice` | Голосовой ввод (base64 WAV) |
| GET | `/memory/{user_id}` | Память пользователя |
| DELETE | `/memory/{user_id}` | Очистить контекст |
| GET | `/plugins` | Список плагинов |
| WS | `/ws/{user_id}` | WebSocket real-time |
#   l u b a  
 