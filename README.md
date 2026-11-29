# nodejs-hw

Express + MongoDB (Mongoose) API для нотаток (GoIT, Node.js).

## Запуск

```bash
npm install
npm run dev   # розробка (nodemon)
npm start     # продакшн
```

Змінні оточення (`.env`): `PORT`, `MONGO_URL`.

## Маршрути

- `GET /notes?page=1&perPage=10&tag=Todo&search=text`
- `GET /notes/:noteId`
- `POST /notes`
- `PATCH /notes/:noteId`
- `DELETE /notes/:noteId`

Усі запити валідуються через celebrate.
