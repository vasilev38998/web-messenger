# Web Messenger

Real-time messaging application (аналог Telegram) с поддержкой PWA.

## Описание

Web Messenger — это современное веб-приложение для обмена сообщениями в реальном времени, разработанное с использованием передовых технологий. Приложение обеспечивает быструю и надежную коммуникацию между пользователями с поддержкой групповых чатов, отправки файлов и push-уведомлений.

## Технологический стек

- **Backend**: NestJS (Node.js)
- **Frontend**: React
- **База данных**: PostgreSQL
- **WebSocket**: Socket.io для реального времени
- **Контейнеризация**: Docker & Docker Compose
- **PWA**: Service Workers для offline поддержки

## Структура проекта

```
web-messenger/
├── backend/          # NestJS сервер
├── frontend/         # React приложение
├── docs/            # Документация проекта
├── docker/          # Docker конфигурация
├── .env.example     # Пример переменных окружения
├── .gitignore       # Git игнор правила
├── LICENSE          # Лицензия MIT
└── README.md        # Этот файл
```

## Быстрый старт

### Предварительные требования

- Node.js 18+ 
- PostgreSQL 13+
- Docker & Docker Compose (опционально)

### Локальная разработка

1. Клонируйте репозиторий:
```bash
git clone <repository-url>
cd web-messenger
```

2. Скопируйте переменные окружения:
```bash
cp .env.example .env
```

3. Отредактируйте файл `.env` согласно вашей конфигурации

4. Установите зависимости:
```bash
# Backend
cd backend
npm install

# Frontend  
cd ../frontend
npm install
```

5. Запустите приложение:
```bash
# Backend (в одном терминале)
cd backend && npm run start:dev

# Frontend (в другом терминале)
cd frontend && npm start
```

### Docker запуск

Для быстрого развертывания всего стека:

```bash
docker-compose up -d
```

Приложение будет доступно по адресам:
- Frontend: http://localhost:3000
- Backend API: http://localhost:3001  
- WebSocket: ws://localhost:3002

## API Документация

Документация API доступна по адресу `/docs` после запуска backend сервера.

## Вклад в проект

1. Forkните репозиторий
2. Создайте feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit ваши изменения (`git commit -m 'Add some AmazingFeature'`)
4. Push в branch (`git push origin feature/AmazingFeature`)
5. Откройте Pull Request

## Лицензия

Этот проект распространяется под лицензией MIT. Смотрите файл `LICENSE` для деталей.