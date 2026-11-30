# nodejs-hw

Express + MongoDB (Mongoose) API для нотаток з авторизацією (GoIT, Node.js).

## Запуск

```bash
npm install
npm run dev   # розробка (nodemon)
npm start     # продакшн
```

Змінні оточення (`.env`): `PORT`, `MONGO_URL`.

## Маршрути

Авторизація:

- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/refresh`
- `POST /auth/logout`

Нотатки (лише для авторизованих):

- `GET /notes?page=1&perPage=10&tag=Todo&search=text`
- `GET /notes/:noteId`
- `POST /notes`
- `PATCH /notes/:noteId`
- `DELETE /notes/:noteId`
