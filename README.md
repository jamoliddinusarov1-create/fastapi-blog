# Blog API

FastAPI'da yozilgan blog backend'i: foydalanuvchilar, postlar, fayl yuklash, real vaqtli chat, Redis keshlash va avtomatik deploy.

**Muallif:** Jamoliddin O'sarov

**Texnologiyalar:** FastAPI · PostgreSQL · SQLAlchemy · Alembic · JWT (OAuth2) · Redis · WebSocket · Pytest · Docker · GitHub Actions · AWS EC2

## Imkoniyatlar

- **Autentifikatsiya:** JWT (OAuth2 password flow), parollar bcrypt bilan xeshlanadi. Login endpointida Redis asosidagi rate limiting bor (daqiqasiga 5 urinish).
- **Postlar:** CRUD, faqat muallif o'z postini tahrirlaydi yoki o'chiradi. Postlar ro'yxati Redis'da keshlanadi, post o'zgarganda kesh tozalanadi.
- **Fayl yuklash:** rasm va fayllar, tur va hajm bo'yicha tekshiruv, foydalanuvchi avatari.
- **Real vaqtli chat:** WebSocket orqali xonalar, shaxsiy xabarlar (DM), onlayn foydalanuvchilar va xabarlar tarixi.
- **Fon vazifalari:** ro'yxatdan o'tganda BackgroundTasks orqali email yuboriladi.
- **Monitoring:** `/health` endpointi server va baza holatini qaytaradi. Production rejimida `/docs` yopiladi.

## API

| Bo'lim | Endpointlar |
| --- | --- |
| Auth | `POST /login` |
| Users | `POST /users/`, `GET /users/me`, `GET /users/{id}` |
| Posts | `POST /posts/`, `GET /posts/`, `GET /posts/my`, `GET /posts/{id}`, `PUT /posts/{id}`, `DELETE /posts/{id}` |
| Upload | `POST /upload/image`, `POST /upload/file`, `POST /upload/images`, `POST /upload/avatar` |
| WebSocket | `/ws`, `/ws/chat/{room}`, `/ws/chat/{room}/{username}`, `/ws/dm/{user_id}`, `GET /ws/rooms`, `GET /ws/online`, `GET /ws/rooms/{room}/history` |

To'liq hujjat server ishga tushgach `http://localhost:8000/docs` manzilida (Swagger UI).

## Docker bilan ishga tushirish

```bash
cp .env.example .env        # SECRET_KEY'ni o'zgartiring
docker compose up --build
```

Bu buyruq API, PostgreSQL va Redis'ni birga ko'taradi, migratsiyalarni avtomatik qo'llaydi. API: `http://localhost:8000`.

## Docker'siz ishga tushirish

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

cp .env.example .env        # DATABASE_URL, SECRET_KEY va boshqalarni kiriting
alembic upgrade head
uvicorn app.main:app --reload
```

PostgreSQL va Redis kompyuteringizda ishlab turgan bo'lishi kerak.

## Testlar

```bash
pytest
```

29 ta test: autentifikatsiya, foydalanuvchilar, postlar va Redis keshlash. Testlar xotiradagi SQLite bazasida ishlaydi, PostgreSQL talab qilinmaydi.

## CI/CD

- `.github/workflows/test.yml`: har bir push va pull request'da testlarni ishga tushiradi.
- `.github/workflows/deploy.yml`: `main` branch'ga push bo'lganda testlar o'tsa, SSH orqali AWS EC2 serverga deploy qiladi (`deploy.sh`: kutubxonalar, migratsiyalar, systemd orqali qayta ishga tushirish).

## Loyiha tuzilishi

```
app/
├── main.py            # FastAPI ilovasi, CORS, routerlar
├── config.py          # .env dan sozlamalar (pydantic-settings)
├── database.py        # SQLAlchemy ulanishi
├── models.py          # User, Category, Post, Message
├── schemas.py         # Pydantic sxemalar
├── oauth2.py          # JWT yaratish va tekshirish
├── cache.py           # Redis kesh
├── middleware/        # Rate limiting
├── routers/           # auth, users, posts, upload, websocket
└── utils/             # Parol xeshlash, email
alembic/               # Migratsiyalar
tests/                 # Pytest testlari
```
