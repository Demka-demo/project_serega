Chess 3D Multiplayer
Description
Chess 3D Multiplayer — это многопользовательская браузерная игра в шахматы, разработанная с использованием Three.js, Node.js и Socket.IO. Проект предоставляет возможность играть в шахматы в режиме реального времени через интернет с визуализацией шахматной доски и фигур в трёхмерном пространстве.
Игроки могут создавать игровые комнаты, приглашать других пользователей, присоединяться к существующим матчам и играть по классическим правилам шахмат. Все игровые действия синхронизируются между клиентами через WebSocket-соединение.


⸻


Features
Регистрация и авторизация пользователей
Создание и подключение к игровым комнатам
Многопользовательская игра в реальном времени
3D визуализация шахматной доски на Three.js
Синхронизация ходов через Socket.IO
Сохранение статистики игроков в MongoDB
История побед и поражений
Адаптивный интерфейс для браузера


⸻


Technologies
Frontend
HTML5
CSS3
JavaScript (ES6)
Three.js
Backend
Node.js
Express.js
Socket.IO
JWT Authentication
bcrypt
Database
MongoDB Atlas
Mongoose


⸻


Project Structure
chess-3d-multiplayer/

server/
├── controllers/
├── models/
├── routes/
├── sockets/
├── middleware/
└── index.js

client/
├── src/
│   ├── game/
│   ├── network/
│   └── ui/
├── index.html
└── style.css

README.md
package.json
.env


⸻


Installation
Clone repository:
git clone https://github.com/yourusername/chess-3d-multiplayer.git
Install dependencies:
npm install
Create .env file:
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
Run project:
npm run dev
or
npm start


⸻


Gameplay
Зарегистрируйтесь или войдите в аккаунт.
Создайте новую комнату или подключитесь к существующей.
Дождитесь второго игрока.
Делайте ходы согласно правилам шахмат.
После завершения партии статистика автоматически сохраняется в базе данных.


⸻


Screenshots
Login Page
Добавьте скриншот страницы авторизации.
Lobby
Добавьте скриншот лобби с комнатами.
3D Chess Board
Добавьте скриншот игровой сцены Three.js.


⸻


Deployment
Проект может быть развернут на Render.com.
Build Command:
npm install
Start Command:
npm start


⸻


Future Improvements
Таймер шахматной партии
Рейтинг игроков (ELO)
Игровой чат
Спектатор режим
Таблица лидеров
Анимации фигур
Поддержка мобильных устройств


⸻


Authors
Student Project
Created with Node.js, Three.js, Socket.IO and MongoDB.****
