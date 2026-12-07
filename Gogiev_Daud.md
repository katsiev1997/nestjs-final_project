# Анализ проекта AutoService Backend — ошибки и способы исправления

NestJS API (PostgreSQL + TypeORM, MongoDB + Mongoose, JWT). Ниже — найденные проблемы по приоритету и конкретные шаги исправления.

---

## Критические (блокируют корректную работу)

### 1. Несовпадение имён переменных окружения

**Где:** `.env`, `src/app.module.ts`, `src/data-source.ts`

В `.env` заданы `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, а код читает `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`.

Сейчас приложение «случайно» работает за счёт дефолтов в коде (`localhost` / `5433` / `postgres` / `autoservice`). Любое изменение `.env` на реальные значения не подхватится.

**Как исправить:**

Вариант A — привести `.env` к именам из кода:

```env
DB_HOST=localhost
DB_PORT=5433
DB_USER=postgres
DB_PASSWORD=postgres
DB_NAME=autoservice
MONGO_URI=mongodb://localhost:27017/autoservice
JWT_SECRET=<длинный-случайный-секрет>
PORT=3000
```

Вариант B — в `app.module.ts` / `data-source.ts` читать `POSTGRES_*` (как в `.env` и `docker-compose.yml`).

Также добавьте `.env.example` без секретов и убедитесь, что `.env` в `.gitignore` (уже есть).

---

### 2. Сущность `WorkOrder` не соответствует миграции и сервису

**Где:** `src/work-orders/entities/work-order.entity.ts`, миграция `InitSchema`, `work-orders.service.ts`, `create-work-order.dto.ts`

- В БД: колонка `serviceId` + FK на таблицу `services`.
- В entity: `@Column() service: string` — строковое поле, не связь.
- В сервисе: `service: { id: serviceId }` и `relations: ['service', ...]`.
- В DTO: `serviceId: string`, хотя в БД это `integer`.

Создание/чтение заказ-нарядов будет падать или писать неверные данные.

**Как исправить:**

1. В entity сделать связь, а не строку:

```ts
@ManyToOne(() => Service, { eager: false })
@JoinColumn({ name: 'serviceId' })
service: Service;
```

Аналогично явно задать `@JoinColumn` для `vehicle` и `mechanic`.

2. В `CreateWorkOrderDto` заменить тип:

```ts
@IsNumber()
@IsNotEmpty()
serviceId: number;
```

3. Зарегистрировать `Service` в модуле:

```ts
TypeOrmModule.forFeature([WorkOrder, Service])
```

4. Перегенерировать/проверить миграцию после правки entity, чтобы схема и код совпадали.

---

### 3. Скрипты `test` / `lint` не соответствуют зависимостям

**Где:** `package.json`

| Скрипт | Что вызывает | Что установлено |
|--------|--------------|-----------------|
| `npm test` / `test:e2e` / `test:cov` | `jest` | Jest **нет**, есть **Vitest** |
| `npm run lint` | `eslint` | ESLint **нет**, есть **oxlint** |
| e2e | `./test/jest-e2e.json` | файла **нет** |

**Как исправить:**

```json
"lint": "oxlint",
"test": "vitest run",
"test:watch": "vitest",
"test:cov": "vitest run --coverage",
"test:e2e": "vitest run --config vitest.config.e2e.ts"
```

Либо поставить `jest` + `eslint` и конфиги — но проще выровнять скрипты под уже лежащие в `devDependencies` инструменты.

---

### 4. Сломанный блок `volumes` в `docker-compose.yml`

**Где:** конец `docker-compose.yml`

`volumes:` с отступом 4 пробела оказывается внутри `services`, а не на верхнем уровне. Именованные тома `pgdata` / `mongodata` объявлены некорректно.

**Как исправить:**

```yaml
services:
  postgres:
    # ...
  mongo:
    # ...

volumes:
  pgdata:
  mongodata:
```

(без отступа у `volumes` относительно корня файла)

---

## Безопасность

### 5. Хардкод JWT-секрета

**Где:** `src/auth/auth.module.ts`, `src/auth/strategies/jwt.strategy.ts`

```ts
secret: process.env.JWT_SECRET || 'super_secret_key_123'
```

В `.env` нет `JWT_SECRET` → всегда используется публичный дефолт.

**Как исправить:**

1. Добавить `JWT_SECRET` в `.env` (длинный случайный ключ).
2. Убрать fallback в коде; при отсутствии переменной падать при старте.
3. Использовать `JwtModule.registerAsync` + `ConfigService` (не `register` + `process.env`).

**Важно:** `JwtModule.register({ secret: process.env.JWT_SECRET })` выполняется при импорте модуля, **до** того как `ConfigModule.forRoot()` подхватит `.env`. `JwtStrategy` читает env уже после загрузки. Если `JWT_SECRET` есть только в `.env`, токены подписываются дефолтом, а проверяются реальным секретом → все запросы с JWT дают 401. Поэтому только `registerAsync`.

---

### 6. Открытые CRUD без авторизации + утечка паролей

**Где:** `users.controller.ts`, `vehicles.controller.ts`, `service-history.controller.ts`; частично `work-orders.controller.ts`

- `GET /users` отдаёт всех пользователей **включая hash пароля** (`find()` без `select`).
- Hash также утекает через `relations: ['owner']` / `['mechanic']` в vehicles и work-orders.
- Регистрация позволяет передать `role: admin` (`CreateUserDto.role` опционален и не ограничен).
- `PATCH/DELETE /users/:id`, все операции с vehicles и service-history — без JWT.
- У work-orders: `GET` открыт; `PATCH` только JWT без ролей — любой client может менять чужие заказы.
- В `UsersService.update` пароль пишется в БД **как есть** (без bcrypt) → логин ломается.

**Как исправить:**

1. На защищённые маршруты: `@UseGuards(AuthGuard('jwt'), RolesGuard)` + `@Roles(...)`.
2. Исключать `password`: `@Column({ select: false })` и/или `@Exclude()` + `ClassSerializerInterceptor`.
3. При регистрации игнорировать `role` с клиента (всегда `CLIENT`); роль менять только admin.
4. В `update` хешировать пароль через bcrypt, если он передан.

---

### 7. `RolesGuard` без проверки наличия `user`

**Где:** `src/auth/guards/roles.guard.ts`

Если guard повесить без `AuthGuard('jwt')`, будет runtime error на `user.role`.

**Как исправить:** всегда комбинировать с JWT-guard; в `RolesGuard` явно:

```ts
if (!user?.role) return false;
return requiredRoles.includes(user.role);
```

---

## Логика и API

### 8. Порт приложения игнорирует `PORT`

**Где:** `src/main.ts` — `app.listen(3000)`, при этом в `.env` есть `PORT=3000`.

**Как исправить:** `await app.listen(process.env.PORT ?? 3000);`

---

### 9. Двойная проверка логина

**Где:** `auth.controller.ts` + `auth.service.ts`

`AuthGuard('local')` уже валидирует пользователя и кладёт его в `req.user`, затем `login(loginDto)` снова ищет пользователя и сравнивает пароль.

**Как исправить:** после LocalStrategy подписывать токен из `req.user`:

```ts
@UseGuards(AuthGuard('local'))
@Post('login')
login(@Request() req) {
  return this.authService.login(req.user); // только sign JWT
}
```

---

### 10. Фильтр автомобилей по `brand` не подключён

**Где:** `VehiclesService.findAll(brand?)` есть, в `VehiclesController.findAll()` параметр не передаётся.

**Как исправить:**

```ts
@Get()
findAll(@Query('brand') brand?: string) {
  return this.vehiclesService.findAll(brand);
}
```

---

### 11. Нет корневого эндпоинта `/`

E2E-тест ждёт `GET /` → `Hello World!`, контроллера нет → 404.

**Как исправить:** добавить health/root controller или поменять e2e на реальный маршрут (например `/api` / `/auth/profile`).

---

### 12. Мусор / заготовки Nest CLI

- `src/auth/entities/auth.entity.ts` — пустой `export class Auth {}`
- `src/auth/dto/create-auth.dto.ts`, `update-auth.dto.ts` — не используются

**Как исправить:** удалить неиспользуемые файлы или заменить на реальные DTO, если нужны.

---

### 13. Нет API каталога услуг (`Service`)

Entity `Service` есть, таблица создаётся миграцией, но нет module/controller/seed. Нельзя создать запись для `serviceId` в work-order без ручного SQL.

**Как исправить:** модуль `ServicesModule` (CRUD) + зарегистрировать `Service` в `TypeOrmModule.forFeature`; либо сидер при старте.

---

### 14. Service History: DTO ≠ schema

**Где:** `create-service-history.dto.ts`, `service-history.schema.ts`

- `description` в schema `required: true`, в DTO `@IsOptional` → без поля будет Mongoose ValidationError (500).
- `photoUrl` есть в schema, нет в DTO → `whitelist: true` всегда выкидывает поле.

**Как исправить:** сделать `description` обязательным в DTO (`@IsNotEmpty`) либо optional в schema; добавить `photoUrl` в DTO с `@IsOptional` / `@IsUrl`.

---

### 15. Нет `ParseIntPipe` на `:id`

`+id` при нечисле даёт `NaN` → 500 от Postgres вместо 400.

**Как исправить:** `@Param('id', ParseIntPipe) id: number` (users, vehicles, work-orders).

---

## Тесты

### 16. Unit-тесты не поднимают зависимости

Спеки создают сервисы без моков репозиториев / JwtService / UsersService → DI упадёт.

E2E импортирует весь `AppModule` (нужны живые Postgres/Mongo) и ожидает несуществующий `/`.

**Как исправить:**

1. Мокать `@InjectRepository` / `getRepositoryToken(User)` и т.д.
2. Для e2e — testcontainers или явный skip без БД; поправить assertion под реальный API.
3. Запускать через Vitest (см. п.3).

---

### 17. `auth.controller.spec.ts` не компилируется

Используются `AuthController` / `AuthService` **без import** → ReferenceError / ошибка tsc.

**Как исправить:** добавить импорты и замокать `AuthService`.

---

## Инфраструктура и зависимости

### 18. `dotenv` не в `dependencies`

`data-source.ts` делает `import * as dotenv from 'dotenv'`. Пакет может прийти транзитивно, но для миграций лучше явно:

```bash
npm i dotenv
```

---

### 19. Dockerfile / образ

- `node:26-alpine` — лучше LTS (`20` или `22`).
- `npm prune --production` → `npm prune --omit=dev`.
- Нет `.dockerignore` → в build-контекст уходят `.env`, `dist`, возможно хостовый `node_modules`.
- Нет `USER` (контейнер от root).
- Миграции: `data-source.ts` указывает на `src/**`, в prod-образе только `dist` → `migration:run` из контейнера не заведётся без отдельного data-source на `dist` или шага миграций на CI/entrypoint.
- Сервис `backend` в compose закомментирован; даже после раскоммента env (`POSTGRES_HOST`) не совпадает с `DB_*` в коде (п.1).

**Как исправить:** добавить `.dockerignore`, LTS-базу, `USER node`, prod data-source / entrypoint с миграциями, согласовать env с п.1.

---

### 20. README — шаблон Nest, не проект

Не описаны Postgres/Mongo, миграции, Swagger (`/api`), роли, переменные окружения. Упоминается Observe, которого в `app.module.ts` нет.

**Как исправить:** заменить README на описание AutoService: `docker compose up -d`, `npm i`, `npm run migration:run`, `npm run start:dev`, список эндпоинтов.

---

### 21. Прочее (средний/низкий приоритет)

| Проблема | Где | Исправление |
|----------|-----|-------------|
| Нет CORS / helmet / rate limit | `main.ts` | включить при необходимости |
| Конфликт bin `typeorm-ts-node-commonjs` (пакет 0.3.20 vs bin TypeORM 1.x) | `package.json` | оставить один способ запуска миграций |
| Скомпилированные `vitest.config.js(.map)` в корне | корень репо | удалить артефакты, оставить `.ts` |
| `VehiclesController` импорты с `.js` | `vehicles.controller.ts` | унифицировать |
| `findOne` / `DELETE` без 404 | services | `NotFoundException` |
| Free-form `status` без enum | DTO | `@IsEnum(...)` |
| `dotenv` только транзитивно | см. п.18 | |
| TypeScript без strict | `tsconfig.json` | постепенно ужесточить |

---

## Рекомендуемый порядок работ

1. Env (`DB_*` ↔ `.env`) + `JWT_SECRET` + `JwtModule.registerAsync`.
2. Починить `WorkOrder` / `Service` entity + DTO + CRUD услуг + миграции.
3. Починить `docker-compose.yml` volumes + `.dockerignore`.
4. Закрыть эндпоинты, убрать пароли из ответов, запретить self-assign `admin`, хеш пароля в `update`.
5. Scripts → Vitest/oxlint; починить спеки (в т.ч. импорты в `auth.controller.spec.ts`).
6. Service-history DTO, `ParseIntPipe`, порт, CORS, README.

---

## Что не проверялось автоматически

- `npm ci` падал с `ECONNRESET`; `tsc` / vitest / oxlint / старт с БД в этой сессии не гонялись.
- После правок entity — проверить миграцию и CRUD через Swagger `/api`.
