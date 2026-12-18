# dry-cleaning

Веб-приложение для химчистки: каталог филиалов, услуг и товаров, оформление заказов, личный кабинет и админ-панель.

## Возможности

- каталог филиалов, услуг и товаров;
- регистрация и вход, роли `USER`, `MODERATOR`, `ADMIN`;
- личный кабинет: профиль, заказы с позициями, отзывы;
- админ-панель: управление филиалами, услугами, товарами, заказами и пользователями;
- скидки по программе лояльности и рейтинг филиалов;
- валидация данных (уникальные телефон и email);
- кеширование через Redis.

## Стек

Java 17, Spring Boot 3.3, Spring MVC, Thymeleaf, Spring Security, Spring Data JPA, PostgreSQL, Redis, Bean Validation, ModelMapper, Maven.

## Запуск

Нужны PostgreSQL (`localhost:5432`, база `dry_cleaning`, пользователь/пароль `postgres`/`postgres`) и Redis (`localhost:6379`). Таблицы создаются автоматически (`ddl-auto=update`).

Модуль контрактов лежит в отдельном репозитории. Перед сборкой установите его:

```bash
git clone https://github.com/twilight-imp/drycleaning-contracts.git
cd drycleaning-contracts
mvn install
```

Затем:

```bash
./mvnw spring-boot:run
```

Приложение доступно на http://localhost:8080.

`docker-compose.yml` в репозитории поднимает Elasticsearch и Kibana для логирования, для работы приложения он не обязателен.
