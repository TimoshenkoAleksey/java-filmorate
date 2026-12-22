# Filmorate (java-filmorate)

RESTful веб-сервис для сообщества оценки и рекомендации фильмов: регистрация пользователей, добавление в друзья, управление фильмами, лайки, поиск и работа с жанрами и возрастными рейтингами. Учебный проект, выполненный индивидуально, с упором на работу с БД, ручные SQL-запросы и тестирование.

## 🚀 Основные возможности

- **Пользователи:** регистрация, обновление, получение данных пользователя.
- **Друзья:** добавление пользователей в список друзей, получение списка друзей, удаление из друзей.
- **Фильмы:** добавление, обновление, удаление и получение фильмов (с жанрами и рейтингом MPA).
- **Лайки:** постановка и снятие лайков, получение списка популярных фильмов.
- **Поиск:** поиск фильмов по названию и режиссёру.
- **Жанры и MPA:** справочники жанров и возрастных рейтингов.

## 🏗 Архитектура

Проект построен по слоистой архитектуре:

- `controller` — REST-контроллеры (`FilmController`, `UserController`, `GenreController`, `MpaController`) и глобальный `ErrorHandler`;
- `service` — бизнес-логика (`FilmService`, `UserService`, `GenreService`, `MpaService`);
- `storage` / `dao` — слой доступа к данным: реализации `FilmDbStorage`, `UserDbStorage`, `FriendshipDbStorage`, `LikesDbStorage`, `GenreDbStorage`, `MpaDbStorage` на `JdbcTemplate` + `RowMapper`; также есть интерфейсы `FilmStorage`, `UserStorage`;
- `model` — доменные модели (`Film`, `User`, `Genre`, `Mpa`, `ErrorResponse`);
- `mapper` — преобразование моделей в DTO и обратно (`FilmMapper`, `UserMapper`, `GenreMapper`, `MpaMapper`);
- `exception` — `ValidationException` и обработка ошибок.

## 🗄 База данных

Схема БД описана в `schema.sql` (и визуально — в `schema.png`). Таблицы:
- `Film`, `Users`, `Likes`, `Mpa`, `Genre`, `GenreFilm`, `Friendship`.

Для ряда полей заданы `UNIQUE`-констрейнты (email пользователя, название MPA, название жанра) и внешние ключи с `ON DELETE CASCADE`.

## 🛠 Технологии

- **Java 11**;
- **Spring Boot** (Spring Web, Spring Data JPA);
- **Maven**;
- **Lombok**;
- **Jackson** (`jackson-datatype-jsr310` для работы с датами);
- **H2** (встроенная БД);
- **JdbcTemplate** + **RowMapper** (ручные SQL-запросы);
- **JUnit 5** (юнит- и интеграционные тесты).

## 🚦 Как запустить

1. Убедитесь, что установлены **Java 11** и **Maven**.
2. В корневой директории проекта выполните:
   ```bash
   mvn clean package
   ```
3. Запустите класс `FilmorateApplication` из IDE или командой:
   ```bash
   mvn spring-boot:run
   ```
4. Приложение будет доступно по адресу `http://localhost:8080`.

## 🧪 Тестирование

В проекте есть тесты (JUnit 5):
- `FilmDbStorageTest`, `FriendshipDbStorageTest`, `GenreDbStorageTest`, `LikesDbStorageTest`, `MpaDbStorageTest`, `UserDbStorageTest`, `FilmorateApplicationTests`.

Для запуска тестов выполните:
```bash
mvn test
```

## 📚 Дополнительно

- `schema.sql` — DDL-скрипт для создания таблиц.
- `data.sql` — начальные данные (MPA и жанры).
- `schema.png` — визуальная ER-диаграмма БД.
- `checkstyle.xml`, `lombok.config`, `suppressions.xml` — настройки стиля и Lombok.
- `HELP.md` — вспомогательная документация (если есть).

---

Проект создан в учебных целях.
