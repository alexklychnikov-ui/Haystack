# Telegram AI Assistant

Telegram-бот: персональный помощник на базе Haystack Agent с контекстным поиском через Pinecone.

## Возможности

- 🤖 Естественный диалог с учётом предыдущих сообщений
- 🐕 Случайные факты о собаках (через Dog API)
- 📸 Случайные фотографии собак с описанием пород (через OpenAI Vision)
- 💾 Контекст диалога сохраняется в Pinecone для извлечения по косинусному сходству

## Установка

1. Клонируйте репозиторий:
```bash
git clone <repository-url>
cd <repository-name>
```

2. Создайте виртуальное окружение:
```bash
python -m venv venv
source venv/bin/activate  # Linux/macOS
# или
venv\Scripts\activate  # Windows
```

3. Установите зависимости:
```bash
pip install -r requirements.txt
```

4. Создайте файл `.env` на основе `env.example`:
```bash
cp env.example .env
```

5. Заполните `.env` своими ключами:
```env
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini
PROXY_API_KEY=s
PROXY_BASE_URL=https://openai.api.proxyapi.ru/v1

PINECONE_API_KEY=...
PINECONE_INDEX_NAME=tgdialog

TELEGRAM_BOT_TOKEN=...

EMBEDDING_MODEL=text-embedding-3-small
```

## Запуск

```bash
python hay/hay-telegram-bot.py
```

Бот начнёт опрос серверов Telegram и будет отвечать на сообщения.

## Переменные окружения

| Переменная | Обязательная | Описание |
|------------|-------------|----------|
| `OPENAI_API_KEY` | Да | API ключ OpenAI |
| `OPENAI_MODEL` | Нет | Модель OpenAI (по умолчанию: `gpt-4o-mini`) |
| `PROXY_API_KEY` | Нет | Ключ для проксирования API |
| `PROXY_BASE_URL` | Нет | Базовый URL прокси OpenAI API |
| `PINECONE_API_KEY` | Да | API ключ Pinecone (или `PYNECONE_API_KEY`) |
| `PINECONE_INDEX_NAME` | Нет | Имя индекса Pinecone (по умолчанию: `tgdialog`) |
| `TELEGRAM_BOT_TOKEN` | Да | Токен Telegram бота от @BotFather |
| `EMBEDDING_MODEL` | Нет | Модель эмбеддингов (по умолчанию: `text-embedding-3-small`) |

## Структура проекта

```
.
├── hay/
│   ├── hay-telegram-bot.py  # Основной файл бота
│   └── WORK_LOG.txt         # Логи работы бота
├── requirements.txt         # Зависимости Python
├── env.example             # Пример переменных окружения
├── .gitignore              # Git ignore файл
└── README.md               # Этот файл
```

## Как работает

1. Бот получает сообщение от пользователя
2. Создаёт эмбеддинг сообщения через OpenAI
3. Извлекает релевантный контекст из Pinecone (по user_id и косинусному сходству)
4. Передаёт контекст и сообщение в Haystack Agent
5. Agent использует инструменты (факты о собаках, картинки) при необходимости
6. Сохраняет диалог (вопрос и ответ) в Pinecone для будущих запросов
