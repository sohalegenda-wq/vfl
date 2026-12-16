# VFL

Публичная платформа Virtual Football League для Telegram Mini App.

## Структура

- `index.html` — публичная часть: клубы, профили, таблица, матчи и статистика.
- `admin.html` — защищённая админ-панель.
- Backend: существующий Cloudflare Worker `vfl-api`.
- Database: существующая Cloudflare D1 `vfl`.

## Публикация

Cloudflare Pages project: `vfl-platform`, production branch: `main`, output directory: корень репозитория. Пуш в `main` запускает production deployment.

Публичный API: `https://vfl-api.damal-mas123456789.workers.dev/api`.

## Админ-панель

Открыть `/admin.html` и ввести действующий Worker secret `ADMIN_TOKEN` либо токен активной учётной записи администратора. Токен используется как Bearer token и хранится только в памяти текущей вкладки.

Не добавляйте токены и другие секреты в GitHub.

## Данные клуба

Состав хранится в поле `clubs.squad_json`. Структура:

```json
{
  "logo_url": "https://example.com/club.png",
  "players": [
    {
      "name": "Player Name",
      "position": "CM",
      "number": "8",
      "photo_url": "https://example.com/player.png"
    }
  ],
  "substitutes": []
}
```

Фото игроков и логотипы указываются HTTPS-ссылками. Для карточек игроков подходят PNG/WebP с прозрачным фоном. Названия позиций: GK, CB, LB, RB, CDM, DM, CM, CAM, LM, RM, LW, RW, ST, CF.

## Матчи и события

В админке создаётся матч, затем сохраняется результат. События матча передаются в API:

- `minute` — минута от 1 до 130;
- `type` — `goal`, `yellow`, `red`, `injury`, `substitution`;
- `club_id` — ID клуба, к которому относится событие;
- `player_name` — игрок;
- `related_player_name` — ассистент для гола;
- `detail` — пояснение события.

Голы и ассисты из событий автоматически попадают в статистику игроков. Дополнительные показатели (сейвы, отборы, перехваты, удары, передачи и минуты) сохраняются через endpoint статистики матча.

## API

Публичные GET endpoints:

- `/api/health`
- `/api/clubs`
- `/api/competitions`
- `/api/matches`
- `/api/matches/:id`
- `/api/competitions/:id/standings`
- `/api/player-stats?competition_id=:id`

Защищённые endpoints используют заголовок `Authorization: Bearer <token>`:

- `POST /api/admin/clubs`
- `PUT /api/admin/clubs/:id`
- `POST /api/admin/competitions`
- `POST /api/admin/competitions/:id/clubs`
- `POST /api/admin/matches`
- `PUT /api/admin/matches/:id/result`
- `GET|PUT /api/admin/matches/:id/stats`

## Турнирная таблица

Таблица строится по сыгранным матчам соревнования. Очки: 3 за победу, 1 за ничью. Сортировка: очки, разница мячей, забитые мячи, название клуба.

## Примечания

VFL использует существующую D1 `vfl` и Worker `vfl-api`; отдельная база не создаётся. База `vfc-manager` не удаляется: лимит для нового проекта не требуется, поскольку VFL D1 уже существует.