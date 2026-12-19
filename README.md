# Corporate IS — Lab 6

Лабораторная работа №6: **Корзина, заказы и промокоды; JWT и права доступа в API; тесты и покрытие**.

Интернет-магазин на Django: каталог из лабораторной №5 дополнен корзиной в базе, оформлением заказов в транзакции с блокировкой остатков, промокодами, письмами через Mailpit, личным кабинетом покупателя, панелью менеджера, JWT-аутентификацией REST API и тестами с покрытием. CRM-часть (сотрудники, отделы, пользователи) и каталог сохранены.

## Стек

- Python 3.13 в контейнере (`python:3.13-slim`), Python 3.15.2 на хосте для IDE/pre-commit
- Django 6.1.4, Django REST Framework 3.18.3
- `djangorestframework-simplejwt==5.5.1`, `django-filter==26.2`, `django-environ==0.14.0`, `psycopg2-binary==2.9.13`, `Pillow==13.0.0`
- PostgreSQL 16 (`pg_trgm`), Docker Compose, Mailpit (`axllent/mailpit`)
- `django-debug-toolbar` 9.0.0 (dev), `ruff==0.17.1`, `pre-commit==4.7.0`, `coverage==7.16.2`

## Что реализовано

### Корзина (`cart`)

- `Cart` — одна корзина на пользователя, у гостя в сессии хранится только `cart_id`; `CartItem` с уникальностью «корзина + товар» и количеством ≥ 1.
- `cart/services.py`: `get_cart()`, `set_quantity()` (ограничивает количество остатком товара), `add_to_cart()`, `merge_carts()` в транзакции.
- Сигнал `user_logged_in` сливает гостевую корзину с пользовательской (суммирует количества с учётом остатков), гостевая корзина удаляется.
- `cart/context_processors.py` добавляет `cart_count` в шапку; у анонима без корзины нет лишнего SQL-запроса, тест лабы №5 на 4 запроса каталога проходит.
- Только POST-операции: `POST /cart/add/<product_id>/`, `POST /cart/update/<product_id>/`; количество 0 удаляет позицию. Шаблон `cart_detail.html`, кнопка «В корзину» на карточке товара.
- Admin корзин с inline `CartItem` и autocomplete товара.

### Заказы (`orders`)

- `PromoCode`: код приводится к верхнему регистру, срок действия, лимит `max_uses`, счётчик `used_count`; `is_valid_now()`.
- `Order`: покупатель, статус (`new → confirmed → shipped → delivered`, отмена из `new`/`confirmed`), доставка (`pickup`/`courier`), суммы `subtotal`, `discount`, `delivery_cost`, `total`, `CheckConstraint courier_order_has_address`.
- `OrderItem` хранит снимок `product_name` и `price` (старые заказы не зависят от изменения цены товара), `OrderStatusLog` — история смены статусов.
- `orders/services.py`: `place_order()` — `@transaction.atomic`, `select_for_update()` товаров в порядке `pk` (защита от гонок и deadlock), проверка активности/остатка, промокод с блокировкой строки, расчёт скидки и доставки (курьер 500 ₽, бесплатно от 5000 ₽ после скидки), списание остатков через `F()`, `used_count + 1`, история, очистка корзины, письмо через `transaction.on_commit`.
- Проверка «курьер ⇒ адрес» есть в трёх местах: `CheckoutForm.clean` (ошибка поля формы), `place_order` (источник истины для всех входов, включая API) и `CheckConstraint` в БД (последний рубеж).
- `change_status()` — переходы только по таблице `Order.TRANSITIONS`, читает строку под `select_for_update`; при отмене возвращает остатки; `cancel_by_customer` перечитывает заблокированную строку, проверяет владельца и статус (нельзя отменить уже подтверждённый заказ по устаревшему объекту).
- Письма `orders/notifications.py` рендерят текстовые шаблоны и отправляют после COMMIT; ошибка SMTP (`OSError`) логируется через `logger.exception` и не отменяет заказ. Настройка Django 6.1 — `MAILERS` (SMTP); `EMAIL_HOST`/`EMAIL_PORT` в web переопределены на `mailpit:1025`, `DEFAULT_FROM_EMAIL` из env. Логгер `orders` настроен в `LOGGING`.
- Форма и страницы заказов: `CheckoutForm`, `CheckoutView`, `OrderListView`, `OrderDetailView`, POST `order_cancel`; шаблоны `checkout.html`, `order_list.html`, `order_detail.html`; ссылки «Корзина», «Мои заказы», «Панель менеджера» в шапке.
- Admin: `OrderAdmin` — позиции и история только для чтения, суммы/статус/покупатель только для чтения, удаление заказа запрещено; действия «Подтвердить», «Передать в доставку», «Отметить доставленными», «Отменить (вернуть товары на склад)» вызывают `change_status`. `PromoCodeAdmin` с поиском/фильтром.
- Команда `setup_groups` создаёт/обновляет группу «Менеджеры магазина» с 12 правами (просмотр/изменение заказов, промокодов, товаров, категорий, отзывов). В локальной БД `manager`: `is_staff=True`, `is_superuser=False`, состоит в этой группе и привязан к сотруднику.

### REST API и права

- JWT: `POST /api/auth/token/` (username/password → `access`, `refresh`), `POST /api/auth/token/refresh/`. В JWT: `user_id`, `token_type`, `exp`, `iat`; access живёт 15 минут, refresh — 7 дней (переменные `JWT_ACCESS_MINUTES`, `JWT_REFRESH_DAYS`).
- По умолчанию DRF: `JWTAuthentication` (первым), `SessionAuthentication`, `DEFAULT_PERMISSION_CLASSES = IsAuthenticated`, пагинация по 20. Каталог явно открыт: `permission_classes = [AllowAny]` у `CategoryViewSet` и `ProductViewSet`; действие отзывов использует `IsAuthenticatedOrReadOnly`.
- Корзина API (нужен access-токен): `GET /api/cart/`, `POST /api/cart/items/`, `PATCH|DELETE /api/cart/items/<product_id>/`. Создание корзины для гостя/сессии осталось для HTML, API требует аутентификацию.
- Заказы API: `GET /api/orders/` (свои для покупателя, все для менеджера), `POST /api/orders/` (оформление из корзины), `GET /api/orders/<id>/`, `POST /api/orders/<id>/cancel/`, `POST /api/orders/<id>/status/` (только `orders.change_order`). `OrderSerializer` только для чтения; `CheckoutSerializer` и `StatusChangeSerializer` — для записи.
- `orders/api.py`: `IsOrderManager` проверяет `orders.change_order`, покупатель получает 403 на смену статуса; чужой заказ в queryset покупателя отсутствует → 404. Менеджер видит все заказы.
- `/api/employees/` закрыт для покупателей: `StrictDjangoModelPermissions` требует `view_<model>` для GET/HEAD (обычный `DjangoModelPermissions` чтение не проверяет). Для покупателя — 403, анонимно — 401, суперпользователь — 200. Явная сортировка `order_by` убирает предупреждение пагинации о неупорядоченном списке.
- Изменение поведения: анонимный запрос больше не получает 403 там, где требуется вход — с JWT первым аутентификатором возвращается **401** (`WWW-Authenticate: Bearer`). Тест `test_review_via_api_requires_auth` обновлён с 403 на 401.

## Структура

```text
corporate-is-lab6/
├── cart/
│   ├── models.py, services.py, signals.py, apps.py, context_processors.py
│   ├── views.py, urls.py, admin.py, api.py
│   ├── templates/cart/cart_detail.html
│   ├── migrations/0001_initial.py
│   └── tests/{test_cart.py, test_api.py}
├── orders/
│   ├── models.py, services.py, notifications.py, forms.py, views.py, urls.py, admin.py
│   ├── serializers.py, api.py
│   ├── templates/orders/{checkout,order_list,order_detail}.html, orders/email/*.txt
│   ├── management/commands/setup_groups.py
│   ├── migrations/0001_initial.py
│   └── tests/{test_services.py, test_views.py, test_api.py}
├── catalog/, accounts/, employees/, config/, templates/
├── requirements/{base,dev}.txt, Dockerfile, docker-compose.yml, .env.example
└── README.md
```

## Запуск в Docker

```powershell
git clone https://github.com/kullerbiller23/corporate-is-lab6.git
cd corporate-is-lab6
Copy-Item .env.example .env
# заполнить SECRET_KEY и пароли; в Linux/macOS: cp .env.example .env
docker compose up -d --build
docker compose exec web python manage.py migrate
docker compose exec web python manage.py setup_groups
docker compose exec web python manage.py seed_catalog --images   # если каталог ещё пуст
docker compose exec web python manage.py createsuperuser
```

- Сайт: <http://localhost:8000/>
- Admin: <http://localhost:8000/admin/>
- Почтовый ящик Mailpit: <http://localhost:8025/>
- Swagger/OpenAPI не подключался; browsable API — на `/api/catalog/products/`, `/api/orders/` и других эндпоинтах.

Для уже существующего volume с БД lab5 данные сохранены: 13 сотрудников, 2 отдела, 10 категорий, 30 товаров, пользователи `admin`, `manager`, `buyer_lab5`. При переносе/запуске уже существующий volume может вызвать предупреждение Compose, что он создан не Compose — это не мешает работе.

### Почта

`MAILERS` в `config/settings/base.py` настроен на SMTP `EMAIL_HOST` (в web — `mailpit`) и `EMAIL_PORT` (1025). Сервис `mailpit` в `docker-compose.yml` публикует веб-интерфейс на 8025. В тестах используется тестовый e-mail backend Django; реальная отправка проверена через Mailpit. После проверки ручного сценария в Mailpit были видны письма «Заказ №… оформлен» и письма об изменении статуса.

## Основные команды

```powershell
docker compose ps
docker compose logs -f web
docker compose exec web python manage.py check
docker compose exec web python manage.py migrate
docker compose exec web python manage.py setup_groups
docker compose exec web python manage.py test --settings=config.settings.test
docker compose exec web coverage run manage.py test --settings=config.settings.test
docker compose exec web coverage report --fail-under=80
docker compose exec web coverage html     # htmlcov/index.html на хосте
```

`config/settings/test.py` использует `MD5PasswordHasher`, чтобы не тратить время на медленный хешер: 30 тестов идут около 0.6 с. Запуск без `--settings=config.settings.test` тоже корректен (около 3.8 с). `coverage` настроен в `pyproject.toml`; `.coverage` и `htmlcov/` в `.gitignore`.

## Тесты и покрытие

- **30 тестов, все OK**: 12 тестов каталога из lab5, 2 теста корзины, 7 тестов сервисов заказов, 3 теста HTML-представлений заказов, 5 API-тестов JWT/заказов/прав и 1 дополнительный тест.
- Дополнительный тест: `cart/tests/test_api.py::CartApiStockLimitTests::test_patch_quantity_more_than_stock_is_limited` — `PATCH /api/cart/items/<id>/` с количеством 999 для товара с остатком 3 возвращает `quantity=3`, `count=3`, `total=3000.00`.
- `coverage report` после дополнительного теста: **TOTAL 1022 statements, 136 missed, 87%**. Наименее покрыты `seed_catalog` (0%, демонстрационная команда), HTML-ветки корзины/заказов и admin-действия; критические сервисы заказов и API — 88–96%.
- Проверено, что 29 исходных тестов после включения JWT дают ожидаемое изменение: тест отзыва каталога с анонимным POST теперь ждёт 401 вместо 403.

## Ручные проверки

- Корзина: добавление, изменение количества (больше остатка → ограничение остатком), слияние гостевой корзины при входе; счётчик в шапке; 4 SQL-запроса страницы каталога сохранены.
- Сервис заказа до появления проверки в сервисе: курьер без адреса → `IntegrityError` `courier_order_has_address`, транзакция откатилась, заказ не создан, остаток и корзина целы; с адресом заказ №2 создан, остаток KT-001 40→38, письмо после COMMIT попало в Mailpit (всего 1 сообщение).
- После добавления проверки в сервис API-заказ курьером без адреса возвращает **400** «Для доставки курьером укажите адрес.», а не 500.
- Checkout через сайт: курьер без адреса → ошибка формы; с адресом и промокодом `student10` → subtotal 2990.00, discount 299.00, delivery 500.00, total 3191.00; остаток KT-001 38→37; письмо; отмена → статус `cancelled`, история `new → cancelled`, остаток 38, `used_count` не уменьшился; второй заказ с тем же промокодом → `used_count=2`, третий → ошибка промокода; после трёх попыток заказ не создан.
- `setup_groups`: «Менеджеры магазина» — 12 прав. `manager`: `is_staff=True`, `is_superuser=False`, в группе, привязан к Смирновой. В admin видна только разрешённая часть; у заказа нет редактируемого статуса и удаления (удаление → 403); действие «Отметить доставленными» для нового заказа даёт предупреждение и не меняет статус; у менеджера в шапке есть «Панель менеджера», у покупателя — нет.
- API-цепочка на реальном HTTP: JWT для buyer/manager/admin; без токена `/api/orders/` → 401; каталог без токена → 200; buyer JWT: `POST /api/cart/items/` → 200, `POST /api/orders/` без адреса → 400, с адресом → 201 (3080.00), отмена заказа → 200 (`new → cancelled`), второй заказ → 201 (1790.00); buyer POST статуса → 403; buyer `GET /api/employees/` → 403; аноним `GET /api/employees/` → 401; superuser → 200 (13); manager видит все заказы, подтверждает второй заказ → 200 (`new → confirmed`), недопустимый переход `confirmed → new` → 400; refresh-токен выдаёт новый access-токен. В JWT: `user_id`, `token_type=access`, срок access 15 минут.
- Письма после ручных/API-проверок видны в Mailpit (SMTP `mailpit:1025`), `MAILERS` использует SMTP-бэкенд, `DEFAULT_FROM_EMAIL = Магазин <shop@example.com>`.

## Счётчик промокода при отмене заказа

`used_count` намеренно **не уменьшается** при отмене: лимит считает факты оформления заказов с промокодом, а не только успешно завершённые покупки. Иначе покупатель мог бы обходить `max_uses`, оформляя и отменяя заказы, а также появилась бы гонка/необходимость сложного пересчёта. Это осознанный консервативный выбор для учебной версии. С точки зрения бизнеса он не всегда справедлив: если заказ отменён по вине магазина (нет товара, ошибка) или покупатель отменил его до подтверждения, клиент может ожидать возврата использования. Для реального сервиса нужно явно описать политику (например, возвращать использование только при отмене менеджером/по вине магазина или при отмене до подтверждения) и реализовать её отдельной операцией с аудитом, а не автоматическим уменьшением счётчика.

## Git-flow

- `main` не изменялся; `develop` — ветка по умолчанию и защищена (PR, approvals=0, запрет force push, только merge commits).
- `feature/cart-orders` → [PR №1](https://github.com/kullerbiller23/corporate-is-lab6/pull/1) → `develop` merge-коммитом; ветка удалена.
- `feature/orders-api` → [PR №2](https://github.com/kullerbiller23/corporate-is-lab6/pull/2) → `develop` merge-коммитом; ветка удалена. В описании PR №2 явно указано изменение поведения API: анонимам теперь 401 вместо 403, `/api/employees/` требует право `view_employee` (закрыт для покупателей `StrictDjangoModelPermissions`).
- Работа по-прежнему идёт через `ruff`/`pre-commit`; форматирование и миграции следуют правилам лабораторной №4.
