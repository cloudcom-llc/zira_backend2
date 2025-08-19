# Zirafest Payment Backend

Django backend для обработки платежей билетов на Zirafest через OCTO Bank.

## Быстрый старт на сервере

```bash
# 1. Клонируем репозиторий
git clone <your-repo-url> zirafest_backend
cd zirafest_backend

# 2. Переименовываем файлы (добавляем расширения)
mv requirements requirements.txt
mv env .env
mv manage manage.py
mv zirafest_init zirafest/__init__.py
mv zirafest_settings zirafest/settings.py
mv zirafest_urls zirafest/urls.py
mv zirafest_wsgi zirafest/wsgi.py
mv payments_init payments/__init__.py
mv payments_apps payments/apps.py
mv payments_models payments/models.py
mv payments_admin payments/admin.py
mv payments_serializers payments/serializers.py
mv payments_services payments/services.py
mv payments_views payments/views.py
mv payments_urls payments/urls.py
mv payment_success templates/payment_success.html
mv README README.md

# 3. Создаем папки если нужно
mkdir -p zirafest payments templates

# 4. Генерируем новый SECRET_KEY
python3 -c "from django.core.management.utils import get_random_secret_key; print('SECRET_KEY=' + get_random_secret_key())"

# 5. Обновляем .env файл с новым ключом
nano .env

# 6. Создаем виртуальное окружение
python3 -m venv venv
source venv/bin/activate

# 7. Устанавливаем зависимости
pip install -r requirements.txt

# 8. Выполняем миграции
python manage.py makemigrations
python manage.py migrate

# 9. Создаем суперпользователя
python manage.py createsuperuser

# 10. Собираем статические файлы
python manage.py collectstatic --noinput

# 11. Тестируем
python manage.py runserver 0.0.0.0:8000
```

## API Endpoints

- `POST /api/payment/uzs/` - Оплата в сумах (Humo/Uzcard)
- `POST /api/payment/usd/` - Оплата в долларах (Bank Card)
- `GET /api/payment/status/<id>/` - Проверка статуса платежа
- `POST /api/payment/notify/` - Webhook от OCTO
- `/admin/` - Админ панель

## Обновленные тарифы

- **Standard**: 2,000,000 UZS (~$159)
- **Gold**: 3,000,000 UZS (~$238)
- **Platinum**: 15,000,000 UZS (~$1,190)

Курс: 12,600 UZS = 1 USD

## После скачивания файлов

После git clone все файлы будут БЕЗ расширений, поэтому нужно их переименовать как показано выше в команде 2.

## Production развертывание

1. Настройте Nginx + Gunicorn
2. Установите SSL сертификат
3. Настройте firewall
4. Убедитесь что DEBUG=False в .env