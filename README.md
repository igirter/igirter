# Игорь Терещенко

**Junior Python Backend Developer · Челябинск**

Разрабатываю API на Python. В дипломном проекте собрал интернет-магазин роутеров и связал оформление заказа с уведомлением в Telegram. Ищу первую позицию Python backend-разработчика.

## Проекты

### [Router Shop — интернет-магазин роутеров](https://github.com/igirter/Router_shop/tree/feature/full-shop)

Покупатель выбирает товар в интерфейсе на React и оформляет заказ через API на FastAPI. Backend передаёт событие в RabbitMQ, а отдельный сервис отправляет уведомление в Telegram. Backend, frontend, брокер и сервис уведомлений запускаются через Docker Compose.

[Точка входа API](https://github.com/igirter/Router_shop/blob/feature/full-shop/backend/main.py) · [Конфигурация четырёх сервисов](https://github.com/igirter/Router_shop/blob/feature/full-shop/docker-compose.yml)

### [Сайт массажиста](https://github.com/igirter/massage_website)

Сайт на React и Vite. Посетитель может посмотреть услуги, цены, опыт специалиста и контакты. Каждый раздел вынесен в отдельный компонент.

[Структура страницы в App.jsx](https://github.com/igirter/massage_website/blob/main/src/App.jsx)
