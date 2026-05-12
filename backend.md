# Структура проекта

```
cinema_full_stac/
├── app
│   ├── api
│   │   ├── v1
│   │   │   ├── endpoints
│   │   │   │   ├── admin
│   │   │   │   │   ├── halls.py
│   │   │   │   │   ├── movies.py
│   │   │   │   │   ├── persons.py
│   │   │   │   │   ├── seat_types.py
│   │   │   │   │   ├── sessions.py
│   │   │   │   │   ├── tariffs.py
│   │   │   │   │   └── ucaller.py
│   │   │   │   ├── auth
│   │   │   │   │   ├── base.py
│   │   │   │   │   ├── phone.py
│   │   │   │   │   ├── recaptcha.py
│   │   │   │   │   ├── sessions.py
│   │   │   │   │   └── totp.py
│   │   │   │   ├── profile
│   │   │   │   │   └── users.py
│   │   │   │   └── public
│   │   │   │       ├── halls.py
│   │   │   │       └── sessions.py
│   │   │   └── api.py
│   │   └── deps.py


# Содержимое файлов

---

### `.gitignore`

```

.env
.env._
!.env.example
_.md
doc.py
!README.md

**pycache**/
_.pyc
_.pyo
\*.pyd

````

---

### `docker-compose.yml`

```yaml
services:
  db:
    image: mysql:8.0
    container_name: lr7_db
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: ${DB_DATABASE}
      MYSQL_USER: ${DB_USERNAME}
      MYSQL_PASSWORD: ${DB_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
    ports:
      - "33061:3306"
    volumes:
      - db_data:/var/lib/mysql
      - ./docker/mysql/:/docker-entrypoint-initdb.d
    networks:
      - cinema-server

  redis:
    image: redis:7.0-alpine
    container_name: cinema_redis
    restart: unless-stopped
    ports:
      - "6379:6379"
    networks:
      - cinema-server
  mailpit:
    image: axllent/mailpit
    container_name: cinema_mail
    restart: unless-stopped
    ports:
      - "8025:8025" # http://localhost:8025
      - "1025:1025" # SMTP порт
    networks:
      - cinema-server
  api:
    build:
      context: .
      dockerfile: docker/api/Dockerfile
    container_name: cinema_api
    restart: unless-stopped
    ports:
      - "8000:8000"
    env_file:
      - .env
    volumes:
      - ./app:/app
    depends_on:
      - db
      - redis
      - mailpit
    environment:
      - PYTHONDONTWRITEBYTECODE=1
      - PYTHONPATH=/
    networks:
      - cinema-server

  minio:
    image: minio/minio
    container_name: cinema_minio
    restart: unless-stopped
    ports:
      - "9000:9000"
      - "9001:9001" # Web
    environment:
      MINIO_ROOT_USER: ${MINIO_ACCESS_KEY}
      MINIO_ROOT_PASSWORD: ${MINIO_SECRET_KEY}
    command: server /data --console-address ":9001"
    volumes:
      - minio_data:/data
    networks:
      - cinema-server

networks:
  cinema-server:
    driver: bridge

volumes:
  db_data:
    driver: local
  minio_data:
    driver: local

````

---

### `app/main.py`

```python
import time
import os
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.staticfiles import StaticFiles
from app.core.config import env
from app.db.mysql.connection import db
from app.models.role import Role
from app.api.v1.api import api_router


app = FastAPI(
    title="Cinema Full Stack API",
    swagger_ui_parameters={"persistAuthorization": True}
    )

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"], # запросы с любых адресов
    allow_credentials=True,
    allow_methods=["*"], # все методы
    allow_headers=["*"], # все заголовки
)

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
STATIC_DIR = os.path.join(BASE_DIR, "static")

app.mount("/static", StaticFiles(directory=STATIC_DIR), name="static")

@app.on_event("startup")
def startup():
    retries = 10
    connected = False
    while retries > 0:
        try:
            db.connect(reuse_if_open=True)
            connected = True
            break
        except Exception as e:
            retries -= 1
            print(f"База данных еще не готова (осталось {retries} попыток)...")
            time.sleep(3)

    if not connected:
        print("Критическая ошибка: не удалось подключиться к БД.")
        return

    # Если подключено
    # try:
    #     if not Role.select().where(Role.name == "Пользователь").exists():
    #         Role.create(name="Пользователь", permissions=json.dumps({"can_buy": True}))
    # finally:
    #     db.close()

app.include_router(api_router)
```

---

### `app/requirements.txt`

```
fastapi==0.104.1
uvicorn==0.24.0.post1
peewee==3.17.0
pymysql==1.1.0
cryptography==41.0.5
bcrypt==4.0.1
PyJWT==2.8.0
python-dotenv==1.0.0
email-validator==2.1.0
redis==5.0.1
requests==2.31.0
pyotp==2.9.0
boto3==1.34.0
botocore==1.34.0
mypy-boto3-s3==1.34.0
python-multipart==0.0.6
jinja2==3.1.2
pillow==12.2.0

```

---

### `app/api/deps.py`

```python
import jwt
import json
from fastapi import Request, Depends, HTTPException
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer
from app.db.redis.connection import redis_client
from app.core.config import env
from  app.models.user import User
from typing import Optional

security = HTTPBearer()
optional_security = HTTPBearer(auto_error=False)

def get_current_token_payload(cred: HTTPAuthorizationCredentials = Depends(security)):
    token = cred.credentials
    try:
        payload = jwt.decode(token, env.SECRET_KEY, algorithms=[env.ALGORITHM])
        jti = payload.get("jti")

        if not jti:
            raise HTTPException(status_code=401, detail="Не верная структура токена")

        session = redis_client.get(f"session:{jti}")
        if not session:
            raise HTTPException(status_code=401, detail="Сессия завершена или токен отозван")

        return payload
    except jwt.ExpiredSignatureError:
        raise HTTPException(status_code=401, detail="Срок действия токена истек")
    except jwt.InvalidTokenError:
        raise HTTPException(status_code=401, detail="Невалидный токен")
    except jwt.PyJWKError:
        raise HTTPException(status_code=401, detail="Невалидный токен")
    except:
        raise HTTPException(status_code=401, detail="Что-то пошло не так auth")

def check_not_authenticated(cred: Optional[HTTPAuthorizationCredentials] = Depends(optional_security)):
    if cred:
        try:
            payload = jwt.decode(cred.credentials, env.SECRET_KEY, algorithms=[env.ALGORITHM])
        except:
            return None
        jti = payload.get("jti")
        if jti and redis_client.get(f"session:{jti}"):
            raise HTTPException(status_code=400, detail="Вы уже авторизованы")
    return None

def get_current_user(payload: dict = Depends(get_current_token_payload)):
    user = User.get_or_none(User.id == payload["id"])
    if not user:
        raise HTTPException(status_code=404, detail="Пользователь не найден")

    if user.status != "active":
        raise HTTPException(status_code=400, detail="Аккаунт не активен или заблокирован")

    return user

def allow_roles(allowed_roles: list[str]):
    def role_checker(user: User = Depends(get_current_user)):
        if user.role_name not in allowed_roles:
            raise HTTPException(
                status_code=403,
                detail=f"Доступ запрещен. Требуемые роли: {allowed_roles}"
            )
        return user
    return role_checker

require_admin = allow_roles(["Администратор"])
require_editor = allow_roles(["Администратор", "Редактор"])
require_cashier = allow_roles(["Администратор", "Кассир"])
require_inspector = allow_roles(["Администратор", "Билетер"])


```

---

### `app/api/v1/api.py`

```python
from fastapi import APIRouter
from app.api.v1.endpoints.profile import (
    users
)
from app.api.v1.endpoints.public import (
    halls,
    sessions as public_sessions
)
from app.api.v1.endpoints.admin import (
    seat_types as admin_seat_types,
    halls as admin_halls,
    ucaller as admin_ucaller,
    tariffs as admin_tariffs,
    movies as admin_movies,
    persons as admin_persons,
    sessions as admin_sessions
)
from app.api.v1.endpoints.auth import (
    base as auth_email,
    phone as auth_phone,
    recaptcha,
    totp as auth_totp,
    sessions as auth_sessions
)

api_router = APIRouter()

# AUTH
api_router.include_router(auth_email.router)
api_router.include_router(auth_phone.router, prefix="/auth/phone", tags=["2FA (Phone)"])
api_router.include_router(auth_totp.router)
api_router.include_router(auth_sessions.router)

# Пользователи и Система
api_router.include_router(recaptcha.router)
api_router.include_router(users.router)

# Публично
api_router.include_router(halls.router)
api_router.include_router(public_sessions.router, tags=["Public: Schedule"])

# Админка
api_router.include_router(admin_ucaller.router, prefix="/admin/ucaller", tags=["Admin: uCaller"])
api_router.include_router(admin_seat_types.router, prefix="/admin/seat-types", tags=["Admin: Seat Types"])
api_router.include_router(admin_halls.router, prefix="/admin/halls", tags=["Admin: Halls"])
api_router.include_router(admin_tariffs.router, prefix="/admin/tariffs", tags=["Admin: Tariffs"])
api_router.include_router(admin_movies.router, prefix="/admin/movies", tags=["Admin: Movies"])
api_router.include_router(admin_persons.router, prefix="/admin/persons", tags=["Admin: Persons"])
api_router.include_router(admin_sessions.router, prefix="/admin/sessions", tags=["Admin: Sessions"])
```

---

### `app/api/v1/endpoints/admin/halls.py`

```python
from typing import List, Any
from fastapi import APIRouter, HTTPException, Depends
from app.db.mysql.connection import get_db, db
from app.models.cinema.hall import Hall, SeatType, Seat
from app.schemas.admin.hall import HallCreateReq, HallUpdateInfoReq, HallRes, SeatUpdateReq
from app.schemas.cinema.hall import HallSchemaRes
from app.schemas.cinema.seat import SeatRes
from app.schemas.responses import SuccessMsgRes
from app.api.deps import require_editor

router = APIRouter()

@router.get ("", response_model=List[HallSchemaRes])
def get_admin_halls_detailed(_: Any = Depends(get_db), user: Any = Depends(require_editor)):
    halls = Hall.select()
    return list(halls)


@router.get("/short", response_model=List[HallRes])
def get_admin_halls(_: Any = Depends(get_db), user: Any = Depends(require_editor)):
    halls = Hall.select()
    return list(halls)

@router.post("", response_model=HallRes)
def create_hall(data: HallCreateReq, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    if Hall.select().where(Hall.name == data.name).exists():
        raise HTTPException(status_code=400, detail="Зал с таким названием уже существует")

    valid_seat_type_ids = {st.id for st in SeatType.select()}

    seen_coords = set()
    seen_seat_numbers = set()

    for row in data.layout.rows:
        for seat in row.seats:
            # Проверка типа места
            if seat.seat_type_id not in valid_seat_type_ids:
                raise HTTPException(status_code=404, detail=f"Неизвестный тип места (id:{seat.seat_type_id})")

            # Проверка дубликатов
            if seat.x_coordinate is not None and seat.y_coordinate is not None:
                coord = (seat.x_coordinate, seat.y_coordinate)
                if coord in seen_coords:
                    raise HTTPException(
                        status_code=400,
                        detail=f"Конфликт: Координаты (x:{seat.x_coordinate}, y:{seat.y_coordinate}) используются более одного раза"
                    )
                seen_coords.add(coord)

            # Проверка дубликатов рядом
            seat_id_str = f"r{row.row_number}s{seat.seat_number}"
            if seat_id_str in seen_seat_numbers:
                raise HTTPException(
                    status_code=400,
                    detail=f"Конфликт: Ряд {row.row_number} Место {seat.seat_number} указано дважды"
                )
            seen_seat_numbers.add(seat_id_str)

    try:
        with db.atomic():
            new_hall = Hall.create(name=data.name)
            seats_to_insert = []

            for row in data.layout.rows:
                for seat in row.seats:
                    seats_to_insert.append({
                        "hall_id": new_hall.id,
                        "seat_type_id": seat.seat_type_id,
                        "row_number": row.row_number,
                        "seat_number": seat.seat_number,
                        "x_coordinate": seat.x_coordinate,
                        "y_coordinate": seat.y_coordinate,
                        "status": "active"
                    })

            for i in range(0, len(seats_to_insert), 100):
                Seat.insert_many(seats_to_insert[i:i+100]).execute()
            return new_hall.__data__

    except Exception as e:
        raise HTTPException(status_code=500, detail=f"Ошибка при сохранении зала: {str(e)}")

@router.get("/{hall_id}", response_model=HallSchemaRes)
def get_admin_hall_by_id(hall_id: int, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    hall = Hall.get_or_none(Hall.id == hall_id)
    if not hall:
        raise HTTPException(status_code=404, detail="Зал не найден")

    hall_data = hall.__data__.copy()
    hall_data['seats'] = [s.__data__ for s in hall.seats]

    return hall_data

@router.put("/{hall_id}", response_model=HallRes)
def update_hall_info(hall_id: int, data:HallUpdateInfoReq, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    hall = Hall.get_or_none(Hall.id == hall_id)
    if not hall:
        raise HTTPException(status_code=404, detail="Зал не найден")

    if data.name:
        if Hall.select().where((Hall.name == data.name) & (Hall.id != hall_id)).exists():
            raise HTTPException(status_code=400, detail="Зал с таким названием уже существует")
        hall.name = data.name

    if data.status:
        hall.status = data.status

    hall.save()

    return hall.__data__

@router.patch("/{hall_id}/seat/{seat_id}", response_model=SeatRes)
def update_seat_status(hall_id: int, seat_id: int, data: SeatUpdateReq,
                        _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    seat = Seat.get_or_none((Seat.id == seat_id) & (Seat.hall_id == hall_id))
    if not seat:
        raise HTTPException(status_code=404, detail="Место не найдено в данном зале")

    if data.seat_type_id is not None:
        if not SeatType.select().where(SeatType.id == data.seat_type_id).exists():
            raise HTTPException(
                status_code=400,
                detail=f"Ошибка: Тип типа {data.seat_type_id} не существует в базе данных"
            )
        seat.seat_type_id = data.seat_type_id

    if data.status is not None:
        seat.status = data.status

    seat.save()

    return seat.__data__

@router.delete("/{hall_id}", response_model=SuccessMsgRes)
def delete_hall(hall_id: int, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    hall = Hall.get_or_none(Hall.id == hall_id)
    if not hall:
        raise HTTPException(status_code=404, detail="Зал не найден")

    if hall.status == 'archived':
        raise HTTPException(status_code=400, detail="Зал уже в архиве")

    hall.status = 'archived'
    hall.save()

    return {"detail": f"Зал {hall.name} (ID: {hall.id}) успешно переведен в архив"}



```

---

### `app/api/v1/endpoints/admin/movies.py`

```python
import datetime
from typing import List, Any
from peewee import IntegrityError, prefetch
from fastapi import APIRouter, Depends, HTTPException
from fastapi import File, UploadFile, Form
from app.db.mysql.connection import get_db
from app.models.cinema.movie import Movie, MovieMedia
from app.schemas.admin.movie import MovieCreateReq, MovieUpdateReq, MovieRes, MovieMediaRes
from app.services.media.s3_service import s3_service
from app.services.media.utils import get_full_media_url, validate_media_file
from app.schemas.responses import SuccessMsgRes
from app.api.deps import require_editor

router = APIRouter()

@router.get("", response_model=List[MovieRes])
def get_movies(_: Any = Depends(get_db), user: Any = Depends(require_editor)):
    movies = Movie.select().where(Movie.deleted_at.is_null())
    media_query = MovieMedia.select()
    movies_with_media = prefetch(movies, media_query)

    result = []
    for movie in movies_with_media:
        movie_data = movie.__data__.copy()

        processed_media = []
        for m in movie.media:
            m_data = m.__data__.copy()
            m_data['url'] = get_full_media_url(m.url)
            processed_media.append(m_data)
        movie_data['media'] = processed_media
        result.append(movie_data)

    return result


@router.post("", response_model=MovieRes)
def create_movie(data: MovieCreateReq, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    if data.tmdb_id is not None:
        if Movie.select().where(Movie.tmdb_id == data.tmdb_id).exists():
            raise HTTPException(status_code=400, detail="Фильм с таким TMDB ID уже существует")

    try:
        new_movie = Movie.create(**data.model_dump())
        if new_movie.status == 'published':
            new_movie.published_at = datetime.datetime.now()
            new_movie.save()

        return new_movie.__data__

    except IntegrityError as e:
        raise HTTPException(status_code=400, detail=f"Ошибка уникальности: в базе уже есть такая запись. Подробности: {str(e)}")
    except Exception as e:
        raise HTTPException(status_code=500, detail=f"Ошибка базы данных: {str(e)}")

@router.get("/{movie_id}", response_model=MovieRes)
def get_movie_by_id(movie_id: int, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    movie = Movie.get_or_none((Movie.id == movie_id) & Movie.deleted_at.is_null())
    if not movie:
        raise HTTPException(status_code=404, detail="Фильм не найден")

    movie_data = movie.__data__.copy()

    movie_data['media'] = []
    for m in movie.media:
        m_data = m.__data__.copy()
        m_data['url'] = get_full_media_url(m.url)
        movie_data['media'].append(m_data)

    return movie_data

@router.post("/{movie_id}/media", response_model=MovieMediaRes)
async def upload_movie_media(
    movie_id: int,
    file: UploadFile = File(...),
    media_type: str = Form(..., description="'poster', 'trailer', 'gallery_image', 'documents'"),
    is_primary: bool = Form(False),
    compress: bool = Form(True),
    _: Any = Depends(get_db),
    user: Any = Depends(require_editor)
):
    movie = Movie.get_or_none(Movie.id == movie_id)
    if not movie:
        raise HTTPException(status_code=404, detail="Фильм не найден")

    if media_type not in ['poster', 'trailer', 'gallery_image', 'documents']:
        raise HTTPException(status_code=400, detail="Неверный тип медиа")

    validate_media_file(file, media_type)

    upload_result = await s3_service.upload_file(
        file=file,
        sub_folder=f"movies/{movie_id}/{media_type}",
        compress=compress
    )

    if is_primary:
        MovieMedia.update(is_primary=False).where(
            (MovieMedia.movie_id == movie_id) &
            (MovieMedia.media_type == media_type)
        ).execute()

    new_media = MovieMedia.create(
        movie_id=movie_id,
        media_type=media_type,
        url=upload_result['key'],
        is_primary=is_primary,
        mime_type=upload_result['mime_type'],
        size_bytes=upload_result['size_bytes']
    )

    res_data = new_media.__data__.copy()
    res_data['url'] = get_full_media_url(new_media.url)
    return res_data

@router.put("/{movie_id}", response_model=MovieRes)
def update_movie(movie_id: int, data: MovieUpdateReq, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    movie = Movie.get_or_none((Movie.id == movie_id) & Movie.deleted_at.is_null())
    if not movie:
        raise HTTPException(status_code=404, detail="Фильм не найден")
    update_data = data.model_dump(exclude_unset=True)

    if 'tmdb_id' in update_data and update_data['tmdb_id'] is not None:
        if Movie.select().where((Movie.tmdb_id == update_data['tmdb_id']) & (Movie.id != movie_id)).exists():
            raise HTTPException(status_code=400, detail="Другой фильм с таким TMDB ID уже существует")
    if 'status' in update_data:
        if update_data['status'] == 'published' and movie.status != 'published':
            movie.published_at = datetime.datetime.now()
        elif update_data['status'] != 'published':
            movie.published_at = None

    for key, value in update_data.items():
        setattr(movie, key, value)

    movie.updated_at = datetime.datetime.now()

    try:
        movie.save()
    except IntegrityError as e:
        raise HTTPException(status_code=400, detail=f"Ошибка уникальности: {str(e)}")

    return movie.__data__

@router.delete("/{movie_id}", response_model=SuccessMsgRes)
def delete_movie(movie_id: int, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    movie = Movie.get_or_none((Movie.id == movie_id) & Movie.deleted_at.is_null())
    if not movie:
        raise HTTPException(status_code=404, detail="Фильм не найден")

    # TODO: Проверка: есть ли активные/будущие сеансы у этого фильма?
    # Если да -> raise HTTPException(400, "Сначала отмените будущие сеансы")

    movie.deleted_at = datetime.datetime.now()
    movie.status = 'archived'
    movie.save()

    return {"detail": f"Фильм '{movie.title}' удален"}
```

---

### `app/api/v1/endpoints/admin/persons.py`

```python
import datetime
from typing import List, Any
from peewee import IntegrityError
from fastapi import APIRouter, Depends, HTTPException, File, UploadFile
from app.db.mysql.connection import get_db
from app.models.cinema.person import Person
from app.schemas.admin.person import PersonCreateReq, PersonUpdateReq, PersonRes
from app.schemas.responses import SuccessMsgRes
from app.api.deps import require_editor
from app.services.media.s3_service import s3_service
from app.services.media.utils import validate_media_file

router = APIRouter()

@router.get("", response_model=List[PersonRes])
def get_persons(_: Any = Depends(get_db), user: Any = Depends(require_editor)):
    try:
        persons = Person.select().where(Person.status != 'deleted')
        return list(persons)
    except Exception as e:
        raise HTTPException(status_code=500, detail=f"Ошибка при получении списка персон: {str(e)}")

@router.post("", response_model=PersonRes)
def create_person(data: PersonCreateReq, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    try:
        # data.model_dump() гарантированно передаст status='active' благодаря Pydantic
        new_person = Person.create(**data.model_dump())
        return new_person
    except IntegrityError as e:
        raise HTTPException(status_code=400, detail=f"Ошибка данных (возможно, неверный формат): {str(e)}")
    except Exception as e:
        raise HTTPException(status_code=500, detail=f"Внутренняя ошибка при создании персоны: {str(e)}")

@router.get("/{person_id}", response_model=PersonRes)
def get_person(person_id: int, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    person = Person.get_or_none((Person.id == person_id) & (Person.status != 'deleted'))
    if not person:
        raise HTTPException(status_code=404, detail="Персона не найдена")
    return person

@router.put("/{person_id}", response_model=PersonRes)
def update_person(person_id: int, data: PersonUpdateReq, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    person = Person.get_or_none((Person.id == person_id) & (Person.status != 'deleted'))
    if not person:
        raise HTTPException(status_code=404, detail="Персона не найдена")

    update_data = data.model_dump(exclude_unset=True)

    if 'status' in update_data and update_data['status'] != 'deleted':
        person.deleted_at = None

    for key, value in update_data.items():
        setattr(person, key, value)

    try:
        person.save()
        return person
    except IntegrityError as e:
        raise HTTPException(status_code=400, detail=f"Ошибка сохранения данных: {str(e)}")
    except Exception as e:
        raise HTTPException(status_code=500, detail=f"Внутренняя ошибка при обновлении: {str(e)}")

@router.delete("/{person_id}", response_model=SuccessMsgRes)
def delete_person(person_id: int, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    person = Person.get_or_none((Person.id == person_id) & (Person.status != 'deleted'))
    if not person:
        raise HTTPException(status_code=404, detail="Персона не найдена")

    try:
        person.status = 'deleted'
        person.deleted_at = datetime.datetime.now()
        person.save()
        return {"detail": f"Персона {person.first_name} {person.last_name} удалена"}
    except Exception as e:
        raise HTTPException(status_code=500, detail=f"Ошибка при удалении персоны: {str(e)}")

@router.post("/{person_id}/photo", response_model=PersonRes)
async def upload_person_photo(
    person_id: int,
    file: UploadFile = File(...),
    _: Any = Depends(get_db),
    user: Any = Depends(require_editor)
):
    person = Person.get_or_none((Person.id == person_id) & (Person.status != 'deleted'))
    if not person:
        raise HTTPException(status_code=404, detail="Персона не найдена")

    validate_media_file(file, "person_photo")

    try:
        if person.photo_url:
            s3_service.delete_file(person.photo_url)
        if person.photo_preview_url:
            s3_service.delete_file(person.photo_preview_url)

        main_result = await s3_service.upload_file(
            file=file,
            sub_folder=f"persons/{person.id}/main",
            compress=True,
            max_size=(800, 1200)
        )

        await file.seek(0)

        preview_result = await s3_service.upload_file(
            file=file,
            sub_folder=f"persons/{person.id}/preview",
            compress=True,
            max_size=(50, 50)
        )

        person.photo_url = main_result['key']
        person.photo_preview_url = preview_result['key']
        person.save()

        return person
    except Exception as e:
        raise HTTPException(status_code=500, detail=f"Ошибка при загрузке фото: {str(e)}")

@router.delete("/{person_id}/photo", response_model=PersonRes)
def delete_person_photo(person_id: int, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    person = Person.get_or_none((Person.id == person_id) & (Person.status != 'deleted'))
    if not person:
        raise HTTPException(status_code=404, detail="Персона не найдена")

    if not person.photo_url and not person.photo_preview_url:
        raise HTTPException(status_code=400, detail="У персоны нет фотографий")

    try:
        if person.photo_url:
            s3_service.delete_file(person.photo_url)
        if person.photo_preview_url:
            s3_service.delete_file(person.photo_preview_url)

        person.photo_url = None
        person.photo_preview_url = None
        person.save()

        return person
    except Exception as e:
        raise HTTPException(status_code=500, detail=f"Ошибка при удалении фото: {str(e)}")
```

---

### `app/api/v1/endpoints/admin/seat_types.py`

```python
from typing import List, Any
from fastapi import APIRouter, Depends, HTTPException
from app.db.mysql.connection import get_db
from app.models.cinema.hall import SeatType
from app.schemas.admin.seat_types import SeatTypeCreateReq, SeatTypeUpdateReq, SeatTypeReq
from app.api.deps import require_editor

router = APIRouter()

@router.get("", response_model=List[SeatTypeReq])
def get_admin_seat_types(_: Any = Depends(get_db), user: Any = Depends(require_editor)):
    types = SeatType.select()
    return list(types)

@router.post("", response_model=SeatTypeReq)
def create_seat_type(data: SeatTypeCreateReq, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    if SeatType.select().where(SeatType.name == data.name).exists():
        raise HTTPException(status_code=400, detail="Тип места с таким названием уже существуе")

    new_type = SeatType.create(**data.model_dump())
    return new_type

@router.put("/{type_id}", response_model=SeatTypeReq)
def update_seat_type(type_id: int, data: SeatTypeUpdateReq, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    seat_type = SeatType.get_or_none(SeatType.id == type_id)
    if not seat_type:
        raise HTTPException(status_code=404, detail="Тип места не найден")

    if data.name:
        # Ищем, нет ли другого типа места с таким же именем (исключая текущий)
        exists = SeatType.select().where(
            (SeatType.name == data.name) & (SeatType.id != type_id)
        ).exists()

        if exists:
            raise HTTPException(status_code=400, detail=f"Тип места с именем '{data.name}' уже существует")

    #только те поля, которые поменялись
    update_data = data.model_dump(exclude_unset=True)
    for key, value in update_data.items():
        setattr(seat_type, key, value)

    try:
        seat_type.save()
    except Exception as e:
        # На случай других ошибок базы данных
        raise HTTPException(status_code=500, detail=f"Ошибка БД: {str(e)}")

    return seat_type
```

---

### `app/api/v1/endpoints/admin/sessions.py`

```python
from typing import List, Any
from fastapi import APIRouter, Depends, HTTPException
from app.db.mysql.connection import get_db, db
from app.models.cinema.session import Session
from app.models.cinema.movie import Movie
from app.schemas.admin.session import SessionCreateReq, SessionUpdateReq, SessionRes, BulkSessionCreateReq, BulkSessionRes
from app.services.cinema.session_service import SessionService
from fastapi.encoders import jsonable_encoder
from app.api.deps import require_editor

router = APIRouter()

@router.get("", response_model=List[SessionRes])
def get_admin_sessions(_: Any = Depends(get_db), user: Any = Depends(require_editor)):
    sessions = Session.select().order_by(Session.start_time.desc())
    return list(sessions)

@router.post("", response_model=SessionRes)
def create_session(data: SessionCreateReq, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    is_valid, error, processed_data = SessionService.validate_session(data)

    if not is_valid:
        raise HTTPException(status_code=400, detail=jsonable_encoder(error))

    new_session = Session.create(**processed_data)
    return new_session

@router.post("/bulk", response_model=BulkSessionRes)
def bulk_create_sessions(data: BulkSessionCreateReq, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    errors = []
    sessions_to_insert = []

    # Сортировка по времени, чтобы проверять коллизии внутри пачки хронологически
    sorted_reqs = sorted(enumerate(data.sessions), key=lambda x: x[1].start_time)

    for original_index, req in sorted_reqs:
        is_valid, error_or_warning, processed_data = SessionService.validate_session(req, index=original_index, in_memory_sessions=sessions_to_insert)

        if not is_valid:
            errors.append(error_or_warning)
        else:
            sessions_to_insert.append(processed_data)
            # Если есть Warning (сломанные места), добавление в ответ
            if error_or_warning:
                errors.append(error_or_warning)

    # Строгая логика: если есть хоть одна критическая ошибка валидации
    critical_errors = [e for e in errors if e.error_type != "WARNING"]
    if critical_errors:
        return BulkSessionRes(success=False, errors=errors)


    created = []
    with db.atomic():
        for s_data in sessions_to_insert:
            created.append(Session.create(**s_data))

    return BulkSessionRes(success=True, created_sessions=created, errors=[e for e in errors if e.error_type == "WARNING"])

@router.put("/{session_id}", response_model=SessionRes)
def update_session(session_id: int, data: SessionUpdateReq, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    session = Session.get_or_none(Session.id == session_id)
    if not session:
        raise HTTPException(status_code=404, detail="Сеанс не найден")

    if data.status:
        session.status = data.status

    if data.tariff_id:
        session.tariff_id = data.tariff_id

    if data.start_time:
        # Пересчет end_time и проверка коллизии
        dummy_req = SessionCreateReq(
            movie_id=session.movie_id.id,
            hall_id=session.hall_id.id,
            tariff_id=data.tariff_id or session.tariff_id.id,
            start_time=data.start_time,
            cleaning_time_minutes=data.cleaning_time_minutes,
            status=session.status
        )

        # Временный хак чтобы `validate_session` не столкнул сеанс сам с собой,
        # временно устанавливается статус cancelled перед проверкой
        old_status = session.status
        session.status = 'cancelled'
        session.save()

        is_valid, error, p_data = SessionService.validate_session(dummy_req)

        # Возвращаем статус
        session.status = old_status
        session.save()

        if not is_valid:
            raise HTTPException(status_code=400, detail=jsonable_encoder(error))

        session.start_time = p_data['start_time']
        session.end_time = p_data['end_time']

    session.save()
    return session

@router.delete("/{session_id}")
def cancel_session(session_id: int, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    session = Session.get_or_none(Session.id == session_id)
    if not session:
        raise HTTPException(status_code=404, detail="Сеанс не найден")

    # Проверяем, есть ли проданные билеты
    from app.models.cinema.session import Ticket
    if Ticket.select().where((Ticket.session_id == session.id) & (Ticket.status == 'active')).exists():
        raise HTTPException(status_code=400, detail="Невозможно отменить сеанс: есть проданные билеты. Оформите возврат.")

    session.status = 'cancelled'
    session.save()
    return {"detail": "Сеанс отменен"}
```

---

### `app/api/v1/endpoints/admin/tariffs.py`

```python
from typing import List, Any
from fastapi import APIRouter, Depends, HTTPException
from app.db.mysql.connection import get_db, db
from app.models.cinema.tariff import Tariff, TariffPrice
from app.models.cinema.hall import SeatType
from app.schemas.admin.tariff import (
    TariffCreateReq, TariffPriceUpdateReq,
    TariffRes, TariffUpdateReq, TariffPriceReq
)
from app.schemas.responses import SuccessMsgRes
from app.api.deps import require_editor

router = APIRouter()

@router.get("", response_model=List[TariffRes])
def get_tariffs(_: Any = Depends(get_db), user: Any = Depends(require_editor)):
    tariffs = Tariff.select()
    result = []
    for t in tariffs:
        data = t.__data__.copy()
        data['prices'] = [p.__data__ for p in t.prices]
        result.append(data)
    return result


@router.post("", response_model=TariffRes)
def create_tariff(data: TariffCreateReq, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    if Tariff.select().where(Tariff.name == data.name).exists():
        raise HTTPException(status_code=400, detail="Тариф с таким названием уже существует")

    valid_types = {st.id for st in SeatType.select(SeatType.id)}

    try:
        with db.atomic():
            new_tariff = Tariff.create(name=data.name)
            prices_to_insert = []
            seen_types = set()
            for p in data.prices:
                if p.seat_type_id not in valid_types:
                    raise HTTPException(status_code=400, detail=f"Тип места {p.seat_type_id} не существует")
                if p.seat_type_id in seen_types:
                    raise HTTPException(status_code=400, detail=f"Тип места {p.seat_type_id} указан дважды")
                seen_types.add(p.seat_type_id)
                prices_to_insert.append({
                    "tariff_id": new_tariff.id,
                    "seat_type_id": p.seat_type_id,
                    "price": p.price
                })
            if prices_to_insert:
                TariffPrice.insert_many(prices_to_insert).execute()
            res_data = new_tariff.__data__.copy()
            res_data["prices"] = prices_to_insert
            return res_data

    except Exception as e:
        raise HTTPException(status_code=500, detail=f"Ошибка БД: {str(e)}")

@router.put("/{tariff_id}", response_model=TariffRes)
def update_tariff(tariff_id: int, data: TariffUpdateReq, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    tariff = Tariff.get_or_none(Tariff.id == tariff_id)
    if not tariff:
        raise HTTPException(status_code=404, detail="Тариф не найден")

    if data.name:
        if Tariff.select().where((Tariff.name == data.name) & (Tariff.id != tariff_id)).exists():
            raise HTTPException(status_code=400, detail="Тариф с таким названием уже существует")
        tariff.name = data.name

    if data.is_active is not None:
        tariff.is_active = data.is_active

    tariff.save()

    res_data = tariff.__data__.copy()
    res_data['prices'] = [p.__data__ for p in tariff.prices]
    return res_data

@router.patch("/{tariff_id}/price", response_model=TariffRes)
def update_tariff_price(tariff_id: int, data: TariffPriceReq, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    tariff = Tariff.get_or_none(Tariff.id == tariff_id)
    if not tariff:
        raise HTTPException(status_code=404, detail="Тариф не найден")

    if not SeatType.select().where(SeatType.id == data.seat_type_id).exists():
        raise HTTPException(status_code=404, detail=f"Тип места {data.seat_type_id} не найден")

    price_entry, created = TariffPrice.get_or_create(
        tariff_id=tariff_id,
        seat_type_id=data.seat_type_id,
        defaults={'price': data.price}
    )

    if not created:
        price_entry.price = data.price
        price_entry.save()

    res_data = tariff.__data__.copy()
    res_data['prices'] = [p.__data__ for p in tariff.prices]
    return res_data

@router.delete("/{tariff_id}", response_model=SuccessMsgRes)
def delete_tariff(tariff_id: int, _: Any = Depends(get_db), user: Any = Depends(require_editor)):
    tariff = Tariff.get_or_none(Tariff.id == tariff_id)
    if not tariff:
        raise HTTPException(status_code=404, detail="Тариф не найден")

    tariff.delete_instance()
    return {"detail": "Тариф удален"}
```

---

### `app/api/v1/endpoints/admin/ucaller.py`

```python
from fastapi import APIRouter, Depends, HTTPException
from app.api.deps import require_admin
from app.services.notifications.ucaller_service import ucaller_client
from app.core.config import env

router = APIRouter()

@router.get("/health")
def ucaller_health(_: None = Depends(require_admin)):
    if not env.PHONE_ENABLE:
        raise HTTPException(status_code=400, detail="Интеграция с телефонией выключена в конфигурации")
    return ucaller_client.health()

@router.get("/service")
def ucaller_sevice_info(_: None = Depends(require_admin)):
    if not env.PHONE_ENABLE:
        raise HTTPException(status_code=400, detail="Интеграция с телефонией выключена в конфигурации")
    return ucaller_client.get_service()

@router.get("/balance")
def ucaller_balance(_: None = Depends(require_admin)):
    if not env.PHONE_ENABLE:
        raise HTTPException(status_code=400, detail="Интеграция с телефонией выключена в конфигурации")
    return ucaller_client.get_balance()
```

---

### `app/api/v1/endpoints/auth/base.py`

```python
from fastapi import APIRouter, FastAPI, Depends, HTTPException, status, Request
from typing import Union
from app.db.mysql.connection import get_db
from app.models.user import User, Role
from app.schemas.auth.base import (
    UserLoginReq,
    UserRegisterReq,
    CodeConfirmReq,
    CodeResendReq,
    Login2FAConfirmReq,
    TokenValidityRes,
    PasswordForgotReq,
    PasswordResetReq,
    MFAAvailableMethodsRes,
    RequiresEmail2FARes, RequiresStrongMFARes
)
from app.schemas.responses import TokenRes, SuccessMsgRes
from app.api.deps import get_current_token_payload, check_not_authenticated
from app.db.redis.connection import redis_client
from app.services.auth.captcha_service import verify_captcha
from app.services.notifications.code_service import generate_and_send_code, verify_email_code
from app.services.auth.auth_service import create_access_token
from app.services.notifications.phone_service import verify_phone_code
from app.core.security import get_password_hash, verify_password
from app.core.config import env

router = APIRouter()

def mask_email(email: str) -> str:
    parts = email.split('@')
    if len(parts) == 2 and len(parts[0]) > 2:
        return f"{parts[0][:2]}***@{parts[1]}"
    return email

def mask_phone(phone: str) -> str:
    if phone and len(phone) >= 11:
        return f"{phone[:2]}(***)***-{phone[-4:-2]}-{phone[-2:]}"
    return phone

def check_strong_mfa_and_respond(user: User, request: Request) -> Union[TokenRes, RequiresStrongMFARes]:
    available_methods = []
    if env.TOTP_ENABLED and user.is_totp_enabled and user.two_factor_secret:
        available_methods.append("totp")
    # if env.PHONE_ENABLE and hasattr(user, 'is_phone_2fa_enabled') and user.is_phone_2fa_enabled and user.phone:
    if env.PHONE_ENABLE and user.is_phone_2fa_enabled and user.phone:
        available_methods.append("phone")

    if available_methods:
        redis_client.setex(f"mfa_pending:{user.email}", 300, "ready_for_mfa")

        return RequiresStrongMFARes(available_methods=available_methods, phone_mask=mask_phone(user.phone) if "phone" in available_methods else None)

    access_token = create_access_token({"sub": user.email, "id": user.id}, request)
    return TokenRes(access_token=access_token)

@router.post("/auth/register", response_model=Union[SuccessMsgRes, TokenRes], tags=["Authentication"])
def register(user_data: UserRegisterReq, request: Request, _: None = Depends(get_db), __: None = Depends(check_not_authenticated)):
    verify_captcha(user_data.captcha_token)
    user = User.select().where(User.email == user_data.email).first()
    user_status = 'pending' if env.EMAIL_ENABLE else 'active'

    # если email уже существует
    if user:
        if user.status == 'active' :
            raise HTTPException(status_code=400, detail="Email уже зарегистрирован")
        # если недорегался
        user.password_hash = get_password_hash(user_data.password)
        user.first_name = user_data.first_name
        user.last_name = user_data.last_name
        user.status = user_status
        user.save()
    else:
        default_role = Role.get(Role.name == "Пользователь")

        user = User.create(
            email=user_data.email,
            password_hash=get_password_hash(user_data.password),
            first_name=user_data.first_name,
            last_name=user_data.last_name,
            role_id=default_role.id,
            status=user_status
        )

    if env.EMAIL_ENABLE:
        generate_and_send_code(user.email, "registration")
        return {"detail": "Код подтверждения регистрации отправлен на почту"}
    else:
        access_token = create_access_token({"sub": user.email, "id": user.id}, request)
        return {"access_token": access_token, "token_type": "bearer"}


@router.post("/auth/register/confirm", response_model=TokenRes, tags=["Authentication"])
def confirm_registration(data: CodeConfirmReq, request: Request, _: None = Depends(get_db), __: None = Depends(check_not_authenticated)):
    if not env.EMAIL_ENABLE:
        raise HTTPException(status_code=400, detail="Отправка писем отключена в настройках сервера")

    verify_email_code(data.email, "registration", data.code)

    user = User.select().where(User.email == data.email).first()
    if not user:
        raise HTTPException(status_code=404, detail="Пользователь не найден")

    if user.status == 'pending':
        user.status = 'active'
        user.is_email_2fa_enabled = True
        user.save()

    access_token = create_access_token({"sub": user.email, "id": user.id}, request)
    return {"access_token": access_token, "token_type": "bearer"}


@router.post("/auth/login", response_model=Union[TokenRes, RequiresEmail2FARes, RequiresStrongMFARes], tags=["Authentication"])
def login(user_data: UserLoginReq, request: Request, _: None = Depends(get_db), __: None = Depends(check_not_authenticated)):

    verify_captcha(user_data.captcha_token)

    user = User.select().where(User.email == user_data.email).first()

    if not user:
        raise HTTPException(status_code=401, detail="Неверный email или пароль")

    if user.status == 'pending':
        raise HTTPException(status_code=403, detail="Аккаунт не подтвержденю. Пожалуйста проверте почту")
    if user.status == 'banned':
        raise HTTPException(status_code=403, detail="Ваш аккаунт заблокирован администратором")

    if not verify_password(user_data.password, user.password_hash):
        user.failed_login_attempts += 1
        user.save()
        raise HTTPException(status_code=403, detail="Неверный email или пароль.")

    if env.EMAIL_ENABLE and user.is_email_2fa_enabled:
        generate_and_send_code(user.email, "login_2fa")
        return RequiresEmail2FARes(detail="Код подтверждения отправлен на почту", email_mask=mask_email(user.email))

    return check_strong_mfa_and_respond(user, request)

@router.post("/auth/logout", tags=["Authentication"])
def logout(payload: dict = Depends(get_current_token_payload)):
    user_id = payload["id"]
    jti = payload["jti"]

    try:
        redis_client.delete(f"session:{jti}")
        redis_client.srem(f"user:{user_id}:sessions", jti)
        return {"detail": "Вы успешно вышли из системы"}
    except Exception as e:
        raise HTTPException(status_code=500, detail="Ошибка при выходе из системы")

#проверка токена на валидность
@router.get("/auth/verify", response_model=TokenValidityRes, tags=["Authentication"])
def verify_token(payload: dict = Depends(get_current_token_payload)):
    return{
        "is_valid": True,
        "user_id": payload["id"],
        "email": payload["sub"],
        "jti": payload["jti"],
        "exp": payload["exp"]
    }

#Востановление пароля
@router.post("/auth/password/forgot", response_model=SuccessMsgRes, tags=["Password Recovery"])
def forgot_password(data: PasswordForgotReq, _: None = Depends(get_db), __: None = Depends(check_not_authenticated)):
    verify_captcha(data.captcha_token)

    user = User.select().where(User.email == data.email).first()

    if not user or user.status != 'active':
        return {"detail": "Если этот email зарегистрирован, на него отправлен код востановления"}

    if env.EMAIL_ENABLE:
        generate_and_send_code(user.email, "password_reset")

    return {"detail": "Если этот email зарегистрирован, на него отправлен код востановления"}

@router.post("/auth/password/reset", response_model=SuccessMsgRes, tags=["Password Recovery"])
def reset_password(data: PasswordResetReq, _: None = Depends(get_db), __: None = Depends(check_not_authenticated)):
    user = User.select().where(User.email == data.email).first()

    if not user or user.status != 'active':
            raise HTTPException(status_code=404, detail="Код подтверждения обязателен")

    if env.EMAIL_ENABLE:
        if not data.code:
            raise HTTPException(status_code=400, detail="Код подтверждения обязателен")
        verify_email_code(user.email, "password_reset", data.code, delete_key=False)

    phone_required = env.PHONE_ENABLE and user.is_phone_2fa_enabled and user.phone

    if phone_required:
        if not data.phone_code:
            raise HTTPException(status_code=400, detail="Для аккаунта включена защита по телефону. Запросите звонок и передайте phone_code.")
        verify_phone_code(user.phone, "password_reset", data.phone_code, delete_key=False)

    if verify_password(data.new_password, user.password_hash):
        raise HTTPException(status_code=400, detail="Новый пароль не может совпадать с текущим. Запросите код и повторите попытку.")

    user.password_hash = get_password_hash(data.new_password)
    # user.failed_login_attempts = 0
    user.two_factor_secret = None
    user.is_totp_enabled = False
    user.save()

    #удаление кодов из редис
    if env.EMAIL_ENABLE:
        redis_client.delete(f"code:password_reset:{user.email}")
    if phone_required:
        redis_client.delete(f"phone_code:password_reset:{user.phone}")

    #завершение всех активных сессий
    session_jtis = redis_client.smembers(f"user:{user.id}:sessions")
    for jti in session_jtis:
        redis_client.delete(f"session:{jti}")
    redis_client.delete(f"user:{user.id}:sessions")

    return {"detail": "Пароль успешно изменен. Google Auth сброшен. Теперь вы можете войти."}

#Почта
@router.post("/auth/login/2fa_email", response_model=Union[TokenRes, RequiresStrongMFARes], tags=["2FA (Email)"])
def login_with_2fa(data_main: Login2FAConfirmReq, request: Request, _: None = Depends(get_db), __: None = Depends(check_not_authenticated)):
    if not env.EMAIL_ENABLE:
        raise HTTPException(status_code=400, detail="Отправка писем отключена в настройках сервера")

    verify_email_code(data_main.email, "login_2fa", data_main.code)

    user = User.select().where(User.email == data_main.email).first()
    if not user or user.status != 'active':
        raise HTTPException(status_code=404, detail="Пользователь не найден или не активен")

    return check_strong_mfa_and_respond(user, request)

#повторно отправить сообщение
@router.post("/auth/code/resend", response_model=SuccessMsgRes, tags=["2FA (Email)"])
def resend_code(data: CodeResendReq, _: None = Depends(get_db), __: None = Depends(check_not_authenticated)):
    if not env.EMAIL_ENABLE:
        raise HTTPException(status_code=400, detail="Отправка писем отключена в настройках сервера")

    verify_captcha(data.captcha_token)

    user = User.select().where(User.email == data.email).first()

    if not user:
        raise HTTPException(status_code=404, detail="Пользователь не найден")
    if user.status == 'active':
        raise HTTPException(status_code=400, detail="Аккаунт уже подтвержден. Используйте вход")

    generate_and_send_code(user.email, "registration")
    return {"detail": f"Новый код отправлен на {user.email}"}
```

---

### `app/api/v1/endpoints/auth/phone.py`

```python
from fastapi import APIRouter, Depends, HTTPException, Request
from app.db.mysql.connection import get_db
from app.models.user import User
from app.schemas.auth.base import (
    PhoneBindConfirmReq, PhoneBindRequestReq,
    LoginPhoneRequestReq, LoginPhoneConfirmReq,
    PasswordResetPhoneCallReq, PhoneUnbindConfirmReq
)
from app.schemas.responses import SuccessMsgRes, TokenRes
from app.api.deps import get_current_token_payload, check_not_authenticated
from app.services.notifications.ucaller_service import ucaller_client
from app.db.redis.connection import redis_client
from app.services.auth.auth_service import create_access_token
from app.services.notifications.phone_service import generate_phone_code, verify_phone_code
from app.services.notifications.code_service import generate_and_send_code, verify_email_code
from app.core.config import env

router = APIRouter()

@router.post("/bind/request", response_model=SuccessMsgRes)
def request_phone_bind(data: PhoneBindRequestReq, payload: dict = Depends(get_current_token_payload), _: None = Depends(get_db)):
    if User.select().where((User.phone == data.phone) & (User.id != payload["id"])).exists():
        raise HTTPException(status_code=400, detail="Этот номер уже используется другим пользователем")

    code = generate_phone_code(data.phone, "bind")
    ucaller_client.init_call(phone=data.phone, code=code, client_nickname=f"user_{payload['id']}")
    return {"detail": "Вам поступит звонок. Введите последние 4 цифры номера."}

@router.post("/bind/confirm", response_model=SuccessMsgRes)
def confirm_phone_bind(data: PhoneBindConfirmReq, payload: dict = Depends(get_current_token_payload), _: None = Depends(get_db)):
    clean_phone = ucaller_client.prepare_phone(data.phone)

    verify_phone_code(data.phone, "bind", data.code)

    user = User.get_by_id(payload["id"])
    user.phone = clean_phone
    user.is_phone_2fa_enabled = True
    user.save()

    return {"detail": "Телефон успешно привязан. Двухфакторная аутентификация по звонку включена."}

@router.post("/login/request", response_model=SuccessMsgRes)
def request_login_call(data: LoginPhoneRequestReq, _: None = Depends(get_db), __: None = Depends(check_not_authenticated)):
    if not redis_client.exists(f"mfa_pending:{data.email}"):
        raise HTTPException(status_code=403, detail="Сначала пройдите подтверждение по почте или введите пароль")

    user = User.select().where(User.email == data.email).first()
    if not user or user.status != 'active':
        raise HTTPException(status_code=404, detail="Пользователь не найден")
    if not user.phone or not user.is_phone_2fa_enabled:
        raise HTTPException(status_code=400, detail="Авторизация по телефону не включена")

    cooldown_key = f"cooldown:phone_login:{user.phone}"
    if redis_client.get(cooldown_key):
        ttl = redis_client.ttl(cooldown_key)
        raise HTTPException(status_code=429, detail="Подождите {ttl} сек. перед новым запросом звонка")

    code = generate_phone_code(user.phone, "login")
    ucaller_client.init_call(phone=user.phone, code=code, client_nickname=f"user_{user.email}")
    redis_client.setex(cooldown_key, 60, "locked")
    return {"detail": "Вам поступит звонок. Введите последние 4 цифры номера."}

@router.post("/login/confirm", response_model=TokenRes)
def confirm_login_call(data: LoginPhoneConfirmReq, request: Request, _: None = Depends(get_db), __: None = Depends(check_not_authenticated)):
    if not redis_client.exists(f"mfa_pending:{data.email}"):
        raise HTTPException(status_code=403, detail="Сессия авторизации истекла. Начните заново.")

    user = User.select().where(User.email == data.email).first()
    if not user or user.status != 'active':
        raise HTTPException(status_code=404, detail="Пользователь не найден")

    verify_phone_code(user.phone, "login", data.code)
    redis_client.delete(f"mfa_pending:{data.email}")
    access_token = create_access_token({"sub": user.email, "id": user.id}, request)
    return {"access_token": access_token, "token_type": "bearer"}

@router.post("/password/reset/phone-request", response_model=SuccessMsgRes)
def request_password_reset_call(data: PasswordResetPhoneCallReq, _: None = Depends(get_db)):
    user = User.select().where(User.email == data.email).first()

    if not user or user.status != 'active':
        return {"detail": "Если аккаунт существует и привязан телефон, вам постуцпит звонок"}

    if env.EMAIL_ENABLE:
        verify_email_code(user.email, "password_reset", data.code, delete_key=False)

    if not User.is_phone_2fa_enabled or not user.phone:
        raise HTTPException(status_code=400, detail="Телефон не привязан к данному аккаунту")

    cooldown_key = f"cooldown:phone_reset:{user.phone}"
    if redis_client.exists(cooldown_key):
        ttl = redis_client.ttl(cooldown_key)
        raise HTTPException(status_code=429, detail=f"Подождите {ttl} сек. перед новым запросом")

    code = generate_phone_code(user.phone, "password_reset")
    ucaller_client.init_call(phone=user.phone, code=code, client_nickname=f"user_{user.email}")
    redis_client.setex(cooldown_key, 60, "locked")

    return {"detail": "Вам поступит звонок. Введите последние 4 цифры входящего звонка."}

# Запрос на отвязку телефона
@router.post("/disable/email-request", response_model=SuccessMsgRes)
def request_unbind_phone(payload: dict = Depends(get_current_token_payload), _: None = Depends(get_db)):
    user = User.get_by_id(payload["id"])

    if not user.phone:
        raise HTTPException(status_code=400, detail="Номер телефона не привязан к этому аккаунту")

    if env.EMAIL_ENABLE:
        generate_and_send_code(user.email, "phone_unbind")
        return {"detail": "Код для отвязки номера отправлен на вашу почту."}

    return {"detail": "Подтверждение по почте отключено. Используйте эндпоинт подтверждения (без кода)."}

# Подтверждение отвязки телефона
@router.post("/disable/email-confirm", response_model=SuccessMsgRes)
def confirm_unbind_phone(data: PhoneUnbindConfirmReq, payload: dict = Depends(get_current_token_payload), _: None = Depends(get_db)):
    user = User.get_by_id(payload["id"])

    if not user.phone:
        raise HTTPException(status_code=400, detail="Номер телефона уже отвязан")

    if env.EMAIL_ENABLE:
        if not data.code:
            raise HTTPException(status_code=400, detail="Код подтверждения из почты обязателен")
        verify_email_code(user.email, "phone_unbind", data.code)

    user.phone = None
    user.is_phone_2fa_enabled = False
    user.save()

    return {"detail": "Номер телефона успешно отвязан от аккаунта"}
```

---

### `app/api/v1/endpoints/auth/recaptcha.py`

```python
import os
from fastapi import APIRouter
from fastapi.responses import FileResponse
from app.core.config import env

router = APIRouter()

CURRENT_DIR = os.path.dirname(os.path.abspath(__file__))
STATIC_HTML_DIR = os.path.abspath(os.path.join(CURRENT_DIR, "..", "..", "..", "..", "static", "html"))

#Капча
@router.get("/auth/captcha-config", tags=["reCapcha"])
def get_captcha_config():
    return {
        "enabled": env.RECAPTCHA_ENABLED,
        "site_key": env.RECAPTCHA_SITE_KEY
    }

@router.get("/test-captcha", tags=["reCapcha"])
def get_captcha_page():
    file_path = os.path.join(STATIC_HTML_DIR, "captcha_test.html")
    if not os.path.exists(file_path):
        return {"error": f"Файл не найден по пути: {file_path}"}
    return FileResponse(file_path)

@router.get("/test-totp", tags=["2FA (TOTP)"])
def get_totp_page():
    file_path = os.path.join(STATIC_HTML_DIR, "totp_setup.html")
    if not os.path.exists(file_path):
        return {"error": f"Файл не найден по пути: {file_path}"}
    return FileResponse(file_path)
```

---

### `app/api/v1/endpoints/auth/sessions.py`

```python
from fastapi import APIRouter, Depends, HTTPException
from typing import List
import json
from app.db.redis.connection import redis_client
from app.schemas.auth.session import SessionInfo
from app.api.deps import get_current_token_payload

router = APIRouter()

#все активные сессии пользователя
@router.get("/auth/sessions", response_model=List[SessionInfo], tags=["Sessions"])
def get_active_sessions(payload: dict = Depends(get_current_token_payload)):
    user_id = payload["id"]
    current_jti = payload["jti"]

    session_jtis = redis_client.smembers(f"user:{user_id}:sessions")

    active_sessions = []
    for jti in session_jtis:
        session_data_str = redis_client.get(f"session:{jti}")
        if session_data_str:
            session_data = json.loads(session_data_str)
            session_data["is_current"] = (jti == current_jti)
            active_sessions.append(session_data)
        else:
            redis_client.srem(f"user:{user_id}:sessions", jti)

    return active_sessions

#отзыв всех сессий пользователя кроме текущей
@router.delete("/auth/sessions/other", tags=["Sessions"])
def revoke_other_sessions(payload: dict = Depends(get_current_token_payload)):
    user_id = payload["id"]
    curent_jti = payload["jti"]

    revoke_count = 0
    session_jtis = redis_client.smembers(f"user:{user_id}:sessions")
    for jti in session_jtis:
        if jti != curent_jti:
            redis_client.delete(f"session:{jti}")
            redis_client.srem(f"user:{user_id}:sessions", jti)
            revoke_count += 1

    return {"detail": f"Успешно. Завершено: {revoke_count} сессий на  других устройствах"}

#отзвать сессию по JWT
@router.delete("/auth/sessions/{jti}", tags=["Sessions"])
def revoke_specific_user_session(jti: str, payload: dict = Depends(get_current_token_payload)):
    user_id = payload["id"]

    #эта сесися принадежит пользователю
    if not redis_client.sismember(f"user:{user_id}:sessions", jti):
        raise HTTPException(status_code=404, detail="Сессия не найдена или не пренадлежит вам")

    try:
        redis_client.delete(f"session:{jti}")
        #обновить список
        redis_client.srem(f"user:{user_id}:sessions", jti)
        return {"detail": "Сессия успешно завершена"}
    except:
        raise HTTPException(status_code=500,detail="Не удалось завершить сессию. Ошибка БД.")

#отзыв всех сессий пользователя
@router.delete("/auth/sessions", tags=["Sessions"])
def revoke_all_sessions(payload: dict = Depends(get_current_token_payload)):
    user_id = payload["id"]
    session_jtis = redis_client.smembers(f"user:{user_id}:sessions")
    if not session_jtis:
        return {"Активные сессии не найдены"}
    for jti in session_jtis:
        redis_client.delete(f"session:{jti}")
    redis_client.delete(f"user:{user_id}:sessions")
    return {"detail": "Все сессии успешно завершены. Вам необходимо войти заново."}
```

---

### `app/api/v1/endpoints/auth/totp.py`

```python
from fastapi import APIRouter, Depends, HTTPException, Request
from app.db.mysql.connection import get_db
from app.models.user import User
from app.schemas.auth.totp import LoginTotpConfirmReq, TotpSetupRes, TotpEnableReq, TotpDisableConfirmReq
from app.schemas.responses import TokenRes, SuccessMsgRes
from app.api.deps import get_current_token_payload, check_not_authenticated
from app.services.auth.totp_service import generate_totp_secret, verify_totp_code
from app.services.auth.auth_service import create_access_token
from app.services.notifications.code_service import generate_and_send_code, verify_email_code
from app.db.redis.connection import redis_client
from app.core.config import env

router = APIRouter()

#TOTP Google auth
#инициализация
@router.get("/auth/totp/setup", response_model=TotpSetupRes, tags=["2FA (TOTP)"])
def setup_totp(payload: dict = Depends(get_current_token_payload), _: None = Depends(get_db)):
    user = User.get_by_id(payload["id"])

    if user.is_totp_enabled and user.two_factor_secret:
        raise HTTPException(status_code=400, detail="Двухфакторная аутентификация уже включена")

    secret, url = generate_totp_secret(user.email)

    user.two_factor_secret = secret
    user.save()

    return {"secret": secret, "url": url}

#подтверждение
@router.post("/auth/totp/enable", response_model=SuccessMsgRes, tags=["2FA (TOTP)"])
def enable_totp(data: TotpEnableReq, payload: dict = Depends(get_current_token_payload), _: None = Depends(get_db)):
    user = User.get_by_id(payload["id"])

    if not user.two_factor_secret:
        raise HTTPException(status_code=400, detail="Сначаала запросите настройку TOTP (/setup)")

    verify_totp_code(user.two_factor_secret, data.code)
    user.is_totp_enabled = True
    user.save()

    return{"detail": "Двухфактораня аутентификация успешно включена"}

#Вход по google auth
@router.post("/auth/login/totp", response_model=TokenRes, tags=["2FA (TOTP)"])
def login_with_totp(data: LoginTotpConfirmReq, request: Request, _: None = Depends(get_db), __: None = Depends(check_not_authenticated)):
    if not env.TOTP_ENABLED:
        raise HTTPException(status_code=400, detail="Google Authenticator отключен сервером")

    if not redis_client.exists(f"mfa_pending:{data.email}"):
        raise HTTPException(status_code=403, detail="Сначала пройдите подтверждение по почте или введите пароль")

    user = User.select().where(User.email == data.email).first()

    if not user or user.status != 'active':
        raise HTTPException(status_code=404, detail="Пользователь не найден или не активен")
    if not user.is_totp_enabled or not user.two_factor_secret:
        raise HTTPException(status_code=400, detail="У пользователя не включен Google Authenticator")

    verify_totp_code(user.two_factor_secret, data.code)

    redis_client.delete(f"mfa_pending:{data.email}")

    access_token = create_access_token({"sub": user.email, "id": user.id}, request)
    return {
        "access_token": access_token,
        "token_type": "bearer"
    }

# Отключение Google Auth
@router.post("/auth/totp/disable/request", response_model=SuccessMsgRes, tags=["2FA (TOTP)"])
def request_disable_totp(payload: dict = Depends(get_current_token_payload), _: None = Depends(get_db)):
    user = User.get_by_id(payload["id"])

    if not user.is_totp_enabled:
        raise HTTPException(status_code=400, detail="Google Authenticator не включен для этого аккаунта")

    if env.EMAIL_ENABLE:
        generate_and_send_code(user.email, "totp_disable")
        return {"detail": "Код для отключения отправлен на вашу почту."}

    return {"detail": "Подтверждение по почте отключено. Используйте эндпоинт подтверждения (без кода) для отключения."}

# Подтверждение отключения Google Auth
@router.post("/auth/totp/disable/confirm", response_model=SuccessMsgRes, tags=["2FA (TOTP)"])
def confirm_disable_totp(data: TotpDisableConfirmReq, payload: dict = Depends(get_current_token_payload), _: None = Depends(get_db)):
    user = User.get_by_id(payload["id"])

    if not user.is_totp_enabled:
        raise HTTPException(status_code=400, detail="Google Authenticator уже отключен")

    if env.EMAIL_ENABLE:
        if not data.code:
            raise HTTPException(status_code=400, detail="Код подтверждения из почты обязателен")
        verify_email_code(user.email, "totp_disable", data.code)

    user.is_totp_enabled = False
    user.two_factor_secret = None
    user.save()

    return {"detail": "Двухфакторная аутентификация (Google Authenticator) успешно отключена"}
```

---

### `app/api/v1/endpoints/profile/users.py`

```python
from fastapi import APIRouter, Depends, HTTPException, File, UploadFile
from app.db.mysql.connection import get_db
from app.models.user import User
from app.api.deps import get_current_token_payload
from app.schemas.user.profile import(
    UserProfileRes, UserProfileUpdateReq, EmailChangeConfirmReq, EmailChangeRequestReq,
    PasswordChangeConfirmReq, PasswordChangeRequestReq
)
from app.schemas.responses import SuccessMsgRes
from app.core.security import verify_password, get_password_hash
from app.core.config import env
from app.services.notifications.code_service import generate_and_send_code, verify_email_code
from app.db.redis.connection import redis_client
from app.services.notifications.ucaller_service import ucaller_client
from app.services.media.s3_service import s3_service
from app.services.media.utils import validate_media_file, get_full_media_url
from app.api.deps import get_current_user

router = APIRouter()

@router.get("/user/me", response_model=UserProfileRes, tags=["User Profile"])
def get_my_profile(payload: dict = Depends(get_current_token_payload), _: None = Depends(get_db), user: User = Depends(get_current_user)):
    user = User.get_by_id(payload["id"])
    return UserProfileRes(**user.__data__)

@router.put("/user/me", response_model=UserProfileUpdateReq, tags=["User Profile"])
def update_my_profile(data: UserProfileUpdateReq, payload: dict = Depends(get_current_token_payload), _: None = Depends(get_db), user: User = Depends(get_current_user)):
    user = User.get_by_id(payload["id"])

    if data.first_name is not None:
        user.first_name = data.first_name
    if data.last_name is not None:
        user.last_name = data.last_name

    if data.phone is not None:
        clean_phone = ucaller_client.prepare_phone(data.phone)

        if clean_phone != user.phone:
            existing_phone = User.select().where((User.phone == clean_phone) & (User.id != user.id)).first()
            if existing_phone:
                raise HTTPException(status_code=400, detail="Этот номер телефона уже используется")
            user.phone = clean_phone

    user.save()
    return UserProfileRes(**user.__data__)

@router.post("/user/me/avatar", response_model=UserProfileRes, tags=["User Profile"])
async def upload_avatar(
    file: UploadFile = File(...),
    payload: dict = Depends(get_current_token_payload),
    _: None = Depends(get_db), user: User = Depends(get_current_user)
):
    user = User.get_by_id(payload["id"])

    validate_media_file(file, "avatar")


    upload_result = await s3_service.upload_file(
        file=file,
        sub_folder=f"users/{user.id}/avatar",
        compress=True,
        max_size=(100, 100)
    )

    if user.avatar_url:
        s3_service.delete_file(user.avatar_url)

    user.avatar_url = upload_result['key']
    user.save()

    return user

@router.delete("/user/me/avatar", response_model=UserProfileRes, tags=["User Profile"])
def delete_avatar(payload: dict = Depends(get_current_token_payload), _: None = Depends(get_db), user: User = Depends(get_current_user)):
    user = User.get_by_id(payload["id"])

    if not user.avatar_url:
        raise HTTPException(status_code=400, detail="Аватар не установлен")

    s3_service.delete_file(user.avatar_url)

    user.avatar_url = None
    user.save()

    return user

@router.post("/user/me/email/request", response_model=SuccessMsgRes, tags=["User Profile"])
def request_email_change(data: EmailChangeRequestReq, payload: dict = Depends(get_current_token_payload), _: None = Depends(get_db), user: User = Depends(get_current_user)):
    user = User.get_by_id(payload["id"])

    if User.select().where(User.email == data.new_email).exists():
        raise HTTPException(status_code=400, detail="Этот email уже занят другим пользователем")
    if env.EMAIL_ENABLE:
        generate_and_send_code(data.new_email, "email_change")
        return {"detail": "Код подтверждения отправлен на адрес {data.new_email}"}

    return {"detail": "Подтверждение по почте отключено. Используйте эндпоинт подтверждения без кода."}

@router.post("/user/me/email/confirm", response_model=SuccessMsgRes, tags=["User Profile"])
def confirm_email_change(data: EmailChangeConfirmReq, payload: dict = Depends(get_current_token_payload), _: None = Depends(get_db), user: User = Depends(get_current_user)):
    user = User.get_by_id(payload["id"])

    if User.select().where((User.email == data.new_email) & (User.id != user.id)).exists():
        raise HTTPException(status_code=400, detail="Этот email уже занят")

    if env.EMAIL_ENABLE:
        if not data.code:
            raise HTTPException(status_code=400, detail="Необходим код подтверждения")
        verify_email_code(data.new_email, "email_change", data.code)

    user.email = data.new_email
    user.save()

    return {"detail": f"Ваш почтовый адрес успешно изменен на {data.new_email}"}

@router.post("/user/me/password/request", response_model=SuccessMsgRes, tags=["User Profile"])
def request_password_change(data: PasswordChangeRequestReq, payload: dict = Depends(get_current_token_payload), _: None = Depends(get_db), user: User = Depends(get_current_user)):
    user = User.get_by_id(payload["id"])

    if not verify_password(data.old_password, user.password_hash):
        raise HTTPException(status_code=400, detail="Неверный текущий пароль")

    if env.EMAIL_ENABLE:
        generate_and_send_code(user.email, "password_reset")
        return {"detail": "Код для изменения пароля отправлен на вашу почту."}

    return {"detail": "Отправка писем отключена. Вы можете сразу изменить пароль."}

@router.post("/user/me/password/change", response_model=SuccessMsgRes, tags=["User Profile"])
def request_password_change(data: PasswordChangeConfirmReq, payload: dict = Depends(get_current_token_payload), _: None = Depends(get_db), user: User = Depends(get_current_user)):
    user = User.get_by_id(payload["id"])

    if not verify_password(data.old_password, user.password_hash):
        raise HTTPException(status_code=400, detail="Неверный текущий пароль")
    if data.old_password == data.new_password:
        raise HTTPException(status_code=400, detail="Новый пароль не может быть таким же, как старый")
    if env.EMAIL_ENABLE:
        if not data.code:
            raise HTTPException(status_code=400, detail="Код подтверждения из почты обязателен")
        verify_email_code(user.email, "password_reset", data.code)

    user.password_hash = get_password_hash(data.new_password)
    user.save()

    session_jtis = redis_client.smembers(f"user:{user.id}:sessions")
    current_jti = payload["jti"]
    for jti in session_jtis:
        if jti != current_jti:
            redis_client.delete(f"session:{jti}")
            redis_client.srem(f"user:{user.id}:sessions", jti)

    return {"detail": "Пароль успешно изменен. Сесси на других устройствах завершены."}
```

---

### `app/api/v1/endpoints/public/halls.py`

```python
from typing import List, Any
from fastapi import APIRouter, Depends, HTTPException
from app.db.mysql.connection import get_db
from app.models.cinema.hall import Hall, SeatType, Seat
from app.schemas.cinema.hall import HallShortRes, HallSchemaRes
from app.schemas.cinema.seat import SeatTypeRes

router = APIRouter()

@router.get("/hall", response_model=List[HallShortRes], tags=["Public: Halls"])
def get_public_halls(_: Any = Depends(get_db)):
    halls = Hall.select().where(Hall.status != 'archived')
    return list(halls)

@router.get("/halls/{hall_id}/schema", response_model=HallSchemaRes, tags=["Public: Halls"])
def get_hall_schema(hall_id: int, _: Any = Depends(get_db)):
    hall = Hall.get_or_none(Hall.id == hall_id)
    if not hall:
        raise HTTPException(status_code=404, detail="Зал не найден")

    seats = Seat.select().where(Seat.hall_id == hall_id)

    hall_data = hall.__data__.copy()
    hall_data['seats'] = [s.__data__ for s in seats]

    return hall_data

@router.get("/seat-types", response_model=List[SeatTypeRes], tags=["Public: Halls"])
def get_public_seat_type(_: Any = Depends(get_db)):
    types = SeatType.select()
    return list(types)
```

---

### `app/api/v1/endpoints/public/sessions.py`

```python
from typing import List, Any
from fastapi import APIRouter, Depends, HTTPException
from app.db.mysql.connection import get_db
from app.models.cinema.session import Session
from app.schemas.admin.session import SessionRes, SessionSeatMapRes
from app.services.cinema.session_service import SessionService
from datetime import datetime

router = APIRouter()

@router.get("/schedule", response_model=List[SessionRes])
def get_public_schedule(_: Any = Depends(get_db)):
    # Только опубликованные сеансы, которые еще не начались
    now = datetime.now()
    sessions = Session.select().where(
        (Session.status == 'published') &
        (Session.start_time > now)
    ).order_by(Session.start_time.asc())

    return list(sessions)

@router.get("/sessions/{session_id}/seats", response_model=SessionSeatMapRes)
def get_session_seats(session_id: int, _: Any = Depends(get_db)):
    session = Session.get_or_none(Session.id == session_id)
    if not session:
        raise HTTPException(status_code=404, detail="Сеанс не найден")

    if session.status not in ['published']:
        raise HTTPException(status_code=400, detail="Сеанс недоступен")

    # Сборка карты мест через Service
    seat_map = SessionService.build_seat_map(session)
    return seat_map
```

---

### `app/core/config.py`

```python
import os
from dotenv import load_dotenv

load_dotenv()

class Settings:
    APP_NAME = os.getenv("APP_NAME", "Untitle app")

    # Database
    DB_DATABASE: str = os.getenv("DB_DATABASE", "cinema")
    DB_USERNAME: str = os.getenv("DB_USERNAME", "user")
    DB_PASSWORD: str = os.getenv("DB_PASSWORD", "pass")
    DB_HOST: str = os.getenv("DB_HOST", "db")
    DB_PORT: int = int(os.getenv("DB_PORT", 3306))

    # JWT
    SECRET_KEY: str = os.getenv("SECRET_KEY", "super-secret-key")
    ALGORITHM: str = os.getenv("ALGORITHM", "HS256")
    ACCESS_TOKEN_EXPIRE_MINUTES: int = int(os.getenv("ACCESS_TOKEN_EXPIRE_MINUTES", 1440))

    # Redis
    REDIS_HOST: str = os.getenv("REDIS_HOST", "redis")
    REDIS_PORT: int = int(os.getenv("REDIS_PORT", 6379))

    # Features Enabled
    EMAIL_ENABLE: bool = os.getenv("EMAIL_ENABLE", "false").lower() == "true"
    RECAPTCHA_ENABLED: bool = os.getenv("RECAPTCHA_ENABLED", "false").lower() == "true"
    TOTP_ENABLED: bool = os.getenv("GOOGLE_AUTHENTICATOR_ENABLED", "false").lower() == "true"

    # External Keys
    RECAPTCHA_SECRET_KEY: str = os.getenv("RECAPTCHA_SECRET_KEY", "")
    RECAPTCHA_SITE_KEY: str = os.getenv("RECAPTCHA_SITE_KEY", "")

    # SMTP
    SMTP_HOST: str = os.getenv("SMTP_HOST", "mailpit")
    SMTP_PORT: int = int(os.getenv("SMTP_PORT", 1025))
    SMTP_FROM: str = os.getenv("SMTP_FROM", "noreply@cinema.local")

    # Код подтверждения почта
    CODE_TTL = int(os.getenv("CODE_TTL_MINUTES", 5)) * 60
    CODE_COOLDOWN = int(os.getenv("CODE_COOLDOWN_SECONDS", 10))

    MINIO_ACCESS_KEY: str = os.getenv("MINIO_ACCESS_KEY", "admin")
    MINIO_SECRET_KEY: str = os.getenv("MINIO_SECRET_KEY", "admin12345")
    MINIO_ENDPOINT: str = os.getenv("MINIO_ENDPOINT", "minio:9000")
    MINIO_BUCKET_NAME: str = os.getenv("MINIO_BUCKET_NAME", "cinema-media")
    MINIO_USE_SSL: bool = os.getenv("MINIO_USE_SSL", "false").lower() == "true"
    MINIO_PUBLIC_URL: str = os.getenv("MINIO_PUBLIC_URL", "http://localhost:9000")

    MAX_IMAGE_SIZE: int = 100 * 1024 * 1024  # 100 MB
    MAX_VIDEO_SIZE: int = 500 * 1024 * 1024 # 500 MB
    ALLOWED_IMAGE_TYPES: list = ["image/jpeg", "image/png", "image/webp"]
    ALLOWED_VIDEO_TYPES: list = ["video/mp4", "video/mpeg", "video/quicktime"]


    # Сервис ucaller
    PHONE_ENABLE=os.getenv("PHONE_ENABLE", "false").lower() == "true"
    UCALLER_SECRET_KEY=os.getenv("UCALLER_SECRET_KEY", "")
    UCALLER_SERVICE_ID=os.getenv("UCALLER_SERVICE_ID", "")
env = Settings()
```
