# Ustudy

O'quv markazi uchun Django veb-sayti: kurslar, spikerlar (mentorlar), filiallar, yangiliklar va "Bepul darsga yoziling" ariza formasi.

## Imkoniyatlar

- **Kurslar** — ro'yxat va batafsil sahifalar (format, davomiyligi, narxi, kimlarga mos, ko'nikmalar, rasm/video)
- **Spikerlar** — mentorlar, kursga bog'lash mumkin
- **Filiallar** — manzil va xaritadagi koordinatalar
- **Yangiliklar** — chop etilgan yangiliklar va ularning sahifalari
- **Arizalar** — tashrif buyuruvchi ismi, telefoni, filial va kursni yuboradi; xodimlar ularni admin panelda kuzatadi
- **Admin panel** — `/admin/` orqali barcha kontentni boshqarish

## Texnologiyalar

Python 3.14 · Django 6.1 · PostgreSQL · Gunicorn · Nginx · Docker Compose

## Loyiha tuzilishi

```
config/      Django sozlamalari va asosiy URL'lar
courses/     Kurslar ilovasi
page/        Bosh sahifa, biz haqimizda, kontaktlar, yangiliklar, spikerlar, filiallar, arizalar
templates/   HTML shablonlar
static/      CSS, JS, rasmlar
nginx/       Nginx konfiguratsiyasi
```

## Sahifalar

| URL | Sahifa |
|-----|--------|
| `/` | Bosh sahifa |
| `/about-us/` | Biz haqimizda |
| `/contacts/` | Kontaktlar |
| `/news/` | Yangiliklar |
| `/speakers/` | Spikerlar |
| `/list_branches/` | Filiallar |
| `/apply/` | Ariza formasi |
| `/courses/list_course/` | Kurslar ro'yxati |
| `/courses/detail_course/<id>/` | Kurs haqida batafsil |
| `/admin/` | Admin panel |

## Lokal ishga tushirish

Python 3.14+ va ishlab turgan PostgreSQL kerak.

```bash
git clone git@github.com:abiya-abiya/Abdulloh_ustudy.git
cd Abdulloh_ustudy
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # so'ng SECRET_KEY va DB_* qiymatlarini to'ldiring
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Brauzerda http://127.0.0.1:8000 ni oching.

## Docker bilan ishga tushirish

```bash
cp .env.example .env          # kamida SECRET_KEY va DB_PASSWORD ni yozing
docker compose up -d --build
docker compose exec web python manage.py createsuperuser
```

Sayt Nginx orqali 80-portda ishlaydi. Konteyner ishga tushganda migratsiyalar va `collectstatic` avtomatik bajariladi.

Foydali buyruqlar:

```bash
docker compose ps             # servislar holati
docker compose logs -f web    # Django loglari
docker compose down           # to'xtatish (volume'lar saqlanib qoladi)
```

> `docker compose down -v` bazani, yuklangan fayllarni va sertifikatlarni ham o'chirib yuboradi.

### Muhit o'zgaruvchilari

| O'zgaruvchi | Tavsif |
|-------------|--------|
| `SECRET_KEY` | Django maxfiy kaliti (majburiy) |
| `DEBUG` | `True` / `False` |
| `ALLOWED_HOSTS` | Vergul bilan ajratilgan hostlar |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | PostgreSQL ulanishi (Docker'da `DB_HOST` avtomatik `db` bo'ladi) |
| `CSRF_TRUSTED_ORIGINS` | Faqat Docker, masalan `https://example.com` |
| `NGINX_CONF` | Faqat Docker: qaysi `nginx/<nom>.conf` ulanadi (standart `http`) |

## Testlar

```bash
python manage.py test
```
