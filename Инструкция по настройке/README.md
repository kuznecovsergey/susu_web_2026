- [Введение](#введение)
- [1 СУБД PostgreSQL](#1-субд-postgresql)
  - [1.1 Установка](#11-установка)
  - [1.2 Создание БД](#12-создание-бд)
  - [1.3 Подключение к новой БД](#13-подключение-к-новой-бд)
- [2 Подготовка SQL и данных](#2-подготовка-sql-и-данных)
  - [2.1 Создание ролей](#21-создание-ролей)
  - [2.2 Создание схемы auth](#22-создание-схемы-auth)
  - [2.3 Создание пользователей](#23-создание-пользователей)
  - [2.4 Создание функций для работы с JWT](#24-создание-функций-для-работы-с-jwt)
  - [2.5 Создание таблиц по проекту](#25-создание-таблиц-по-проекту)
  - [2.6 Итоговая таблица доступов](#26-итоговая-таблица-доступов)
- [3 PostgREST](#3-postgrest)
  - [3.1 Установка](#31-установка)
  - [3.2 Настройка конфигурации PostgREST](#32-настройка-конфигурации-postgrest)
  - [3.3 Запуск PostgREST](#33-запуск-postgrest)
  - [3.4 Возможные ошибки при запуске](#34-возможные-ошибки-при-запуске)
    - [3.4.1 Проверить в PATH путь до PostgreSQL](#341-проверить-в-path-путь-до-postgresql)
    - [3.4.2 Если до сих пор ошибка](#342-если-до-сих-пор-ошибка)
    - [3.4.3 Ошибки Failed listening for database](#343-ошибки-failed-listening-for-database)
    - [3.4.4 Ошибка Windows defender](#344-ошибка-windows-defender)
- [4 Настройка OpenApi и Swagger](#4-настройка-openapi-и-swagger)
  - [4.1 Схема OpenApi](#41-схема-openapi)
  - [4.2 Расширение Swagger](#42-расширение-swagger)
- [5 Тестирование API при помощи Swagger](#5-тестирование-api-при-помощи-swagger)
  - [5.1 Получение JWT](#51-получение-jwt)
  - [5.2 Выполнение CRUD для основной таблицы](#52-выполнение-crud-для-основной-таблицы)
    - [5.2.1 POST. Создание записи](#521-post-создание-записи)
    - [5.2.2 GET. Чтение списка](#522-get-чтение-списка)
    - [5.2.3 GET. Чтение одной конкретной записи](#523-get-чтение-одной-конкретной-записи)
    - [5.2.4 PATCH. Обновление записи](#524-patch-обновление-записи)
    - [5.2.5 DELETE. Удаление записи](#525-delete-удаление-записи)
  - [5.3 Получение списка пользователей из-под администратора](#53-получение-списка-пользователей-из-под-администратора)
  - [5.4 Формат ошибкок](#54-формат-ошибкок)
- [6 Запуск шаблона React](#6-запуск-шаблона-react)
  - [6.1 Установка завимимостей](#61-установка-завимимостей)
  - [6.2 Запуск сборки и сервера](#62-запуск-сборки-и-сервера)
  - [6.3 Проверка работоспособности шаблона](#63-проверка-работоспособности-шаблона)
  - [6.4 Повторный запуск и остановка](#64-повторный-запуск-и-остановка)
  - [6.5 Команды фронтенда](#65-команды-фронтенда)
  - [6.6 Если что-то не запускается](#66-если-что-то-не-запускается)

# Введение

В качестве СУБД будет выступать PostgreSQL.
Backend разворачивается автоматически через PostgREST.

Видеоинструкция:
[https://nextcloud.ntcplt.ru/s/eSNqsNxsRXN3XAR](https://nextcloud.ntcplt.ru/s/eSNqsNxsRXN3XAR)

# 1 СУБД PostgreSQL
## 1.1 Установка
Требуется версия > 14.

Если еще не установлена, скачать инсталлятор можно с сайта официального поставщика : [PostgreSQL](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads).

## 1.2 Создание БД
Для работы потребуется создать новую БД `app_web`. Необходимо подключиться к стандартной БД Postgres и создать:
```sql
create database app_web
```

## 1.3 Подключение к новой БД
Необходимо подключиться к созданной новой БД, на примере DBeaver:

![alt text](images_md/image-14.png)

В PostgreSQL сами БД не имют паролей, пароли у пользователей, подключаться можно стандартным пользователем postgres и его паролем.

Если все таблицы создавать в стандартной БД, то в дальнейшем в swagger могут попасть таблицы из других проектов из схемы public. 

# 2 Подготовка SQL и данных
Полный рабочий скрипт можно посмотреть [тут](./full_bd.sql). 

Требуется:
1) Для пользоваетля  с ролью `app_user` вписать свои `Фамилия Имя`.
2) Можно заменить логины и пароли
3) Заменить секрет для JWT
3) Создать таблицы по проекту 
4) На забыть в конце раздать гранты на свои таблицы для созданных ролей

Подробнее - ниже. Свой варинат SQL рекомнедуется не терять и сохранить в отдельный файл в проекте.

## 2.1 Создание ролей
В проекте используется 2 роли: Пользователь и Администратор. Также создается роль anon для доступа к процедуре login без авторизации:

```sql
create role anon nologin;
create role app_user nologin;  comment on role app_user  is 'Пользователь';
create role app_admin nologin; comment on role app_admin is 'Администратор';
create role authenticator login noinherit password 'postgrest_local';

grant anon      to authenticator;
grant app_user  to authenticator;
grant app_admin to authenticator;

grant usage on schema public to anon, app_user, app_admin;
```

## 2.2 Создание схемы auth
Схема `auth` буедт содержать таблицы пользователей и функции, которые не должны быть доступны из-вне:

```sql
-- Схема для аутентификации, недоступна из public
create schema if not exists auth;
-- Расширение для криптографии
create extension if not exists pgcrypto schema auth;
create extension if not exists plpgsql;

revoke all on schema auth from public;
```

## 2.3 Создание пользователей
Требуется минимум 1 пользователь с ролью `app_user` и минимум 1 пользователь с ролью `app_admin`. Для пользоваетля  с ролью `app_user` вписать свои `Фамилия Имя`. Можно менять логины и пароли, главное их потом не забыть.
```sql
-- Пользователи
create table if not exists auth.users (
  id        integer generated by default as identity primary key,
  login     text not null unique,
  role      text not null, -- Должно совпадать с созданными ролями
  name      text not null,
  pass_hash text not null
);
-- Логины, имена, пароли
insert into auth.users(login, role, name, pass_hash) values
  ('user1', 'app_user',  'Иванов', auth.crypt('1234',      auth.gen_salt('bf'))),
  ('user2', 'app_admin', 'Петров', auth.crypt('admin1234', auth.gen_salt('bf')))
on conflict (login) do nothing;

-- Отзываем доступ из public
revoke all on all tables in schema auth from public;
revoke all on all sequences in schema auth from public;
```

## 2.4 Создание функций для работы с JWT
Не меняется:
```sql
-- Переводит набор байтов в base64 URL
create or replace function auth.to_base64url(b bytea) returns text
language sql immutable
set search_path = pg_temp
as $$
  select rtrim(replace(replace(replace(encode(b, 'base64'), chr(10), ''), '+','-'), '/','_'), '=');
$$;
```

Требуется заменить `jwt_secret` на собственный. Воспользоваться генератором GUID, например [https://www.uuidgenerator.net/guid](https://www.uuidgenerator.net/guid):
```sql
-- Создает валидный и подписанный токен JWT
create or replace function auth.get_jwt_token(payload json) returns text
language plpgsql immutable
set search_path = auth, public, pg_temp
as $$
declare
  jwt_secret  text := 'a60c74c2-6273-494f-b39e-8deb94567487';
  jwt_header  text := auth.to_base64url(convert_to('{"alg":"HS256","typ":"JWT"}', 'UTF8'));
  jwt_payload text := auth.to_base64url(convert_to(payload::text, 'UTF8'));
begin
  return jwt_header || '.' || jwt_payload || '.' ||
         auth.to_base64url(auth.hmac(jwt_header || '.' || jwt_payload, jwt_secret, 'sha256'));
end $$;
```

Не меняется:
```sql
-- Возвращает JWT токен в обмен на логин и пароль
create or replace function public.login(username text, password text)
returns json
language plpgsql
security definer
set search_path = auth, public, pg_temp
as $$
declare
  u      record;
  claims json;
begin
  select usr.login, usr.name, usr.pass_hash, usr.role,
         shobj_description(r.oid, 'pg_authid') as role_name
    into u
    from auth.users usr
         left join pg_roles r on r.rolname = usr.role
   where usr.login = username;

  if not found or u.pass_hash <> auth.crypt(password, u.pass_hash) then
    perform pg_sleep(0.3);
    raise exception 'Неверный логин или пароль' using errcode = '28000';
  end if;
  
  if u.role_name is null then
    perform pg_sleep(0.3);
    raise exception 'У пользователя задана некоррекная роль' using errcode = '28000';
  end if;

  claims := json_build_object(
    'role',     u.role,
    'roleName', u.role_name,
    'isAdmin',  u.role = 'app_admin',
    'login',    u.login,
    'name',     u.name,
    'exp',      extract(epoch from now() + interval '8 hours')::bigint
  );

  return json_build_object('token', auth.get_jwt_token(claims));
end $$;

revoke all on function public.login(text,text) from public;
grant execute on function public.login(text, text) to anon, app_user, app_admin;
```

Не меняется:
```sql
-- Возвращает данные по текущей сессии
create or replace function public.me() returns jsonb
language sql
set search_path = pg_catalog
as $$
  select coalesce(nullif(current_setting('request.jwt.claims', true), ''),
                  '{"role": "anon", "isAdmin": false}')::jsonb;
$$;

revoke all on function public.me() from public;
grant execute on function public.me() to anon, app_user, app_admin;
```

## 2.5 Создание таблиц по проекту
Необходимо создать свои таблицы согласно требованиям к проекту.

В качестве **примера** рассмотрим таблицу студентов с двумя справочными таблицами. 

Приветствуется комментирование названий таблиц и их столбцов - это будет зафиксировано при генерации OpenApi и будет видно в swagger в дальнейшем как описание сущностей.

Создаем первую справочную таблицу:
```sql
create table if not exists public.groups (
  id serial primary key,
  name varchar(64) unique not null
);

comment on table public.groups is 'Справочник групп';
comment on column public.groups.name is 'Наименование';

insert into public.groups(name) values 
 ('ЕТ-202'), ('ЕТ-203'), ('ЕТ-210'), ('ЕТ-212');
commit;
```

Создаем вторую справочную таблицу:
```sql
create table if not exists public.hobbies (
  id serial primary key,
  name varchar(64) unique not null
);

comment on table public.hobbies is 'Справочник увлечений';
comment on column public.hobbies.name is 'Наименование';

insert into public.hobbies(name) values 
 ('Тестирование'), ('Фронтенд'), ('Анатитика'), ('Бэкенд'), ('Фуллстек');
commit;
```

Можно сразу заполинить справочные табилцы из БД, а можно и позже из-под администратора.

Создаем основную таблицу:
```sql
create table if not exists public.students (
  id              serial primary key,
  group_id        integer not null references public.groups(id),
  hobby_id        integer references public.hobbies(id),
  full_name       varchar(128) not null,
  birth_date      date not null,
  coursework      varchar(128) not null,
  check (birth_date >= to_date('1990-01-01', 'YYYY-MM-DD'))
);
comment on table public.students is 'Студенты';

create index on public.students(group_id);
create index on public.students(hobby_id);
create unique index students_full_name_birth_date_uidx
  on public.students(upper(full_name), birth_date);

comment on column public.students.group_id is 'Группа';
comment on column public.students.hobby_id is 'Увлечение';
comment on column public.students.full_name is 'ФИО';
comment on column public.students.birth_date is 'Дата рождения';
comment on column public.students.coursework is 'Работа по курсу';
```

Выдаем гранты на созданные роли, иначе всегда будет 401 даже с токеном JWT:
```sql
grant select, insert, update, delete on public.students to app_user, app_admin;
grant usage, select on all sequences in schema public to app_user, app_admin;
-- Для пользователя справочники только на чтение
grant select on public.groups, public.hobbies to app_user; 
-- Для администратора справочники с полным доступом
grant select, insert, update, delete on public.groups, public.hobbies to app_admin;
```

## 2.6 Итоговая таблица доступов

<table>
  <tr>
    <th>Ресурс</th>
    <th>Доступ</th>
    <th>anon (публичный)</th>
    <th>app_user (Пользователь)</th>
    <th>app_admin (Администратор)</th>
  </tr>
  <tr>
    <td>login()</td>
    <td>Вызов</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
  </tr>
  <tr>
    <td>me()</td>
    <td>Вызов</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
  </tr>
  <tr>
    <td rowspan="2">Справочные таблицы</td>
    <td>read</td>
    <td>-</td>
    <td>+</td>
    <td>+</td>
  </tr>
  <tr>
    <td>insert, update, delete</td>
    <td>-</td>
    <td>-</td>
    <td>+</td>
  </tr>
  <tr>
    <td>Основная таблица</td>
    <td>read, insert, update, delete</td>
    <td>-</td>
    <td>+</td>
    <td>+</td>
  </tr>
</table>

# 3 PostgREST
## 3.1 Установка
Скачать можно последний релиз с гитхаба: [github.com](https://github.com/PostgREST/postgrest/releases), например, postgrest-v16.6-windows-x86-64.zip.
![alt text](images_md/image.png)

Либо можно взять уже настроенное решение с конфигом из файлов: [PostgREST](./PostgREST). Варианты:
* Скачать проект как архив целиком
  ![alt text](images_md/image-48.png)
* Склонировать проект через git
* Скачать только директорию через [tehttps://downgit.github.io/xt](https://downgit.github.io/)

Если используется MacOS или Linux, то решения так же есть и для них, посмотреть информацию по установке тут: [Install PostgREST](https://docs.postgrest.org/en/v16/tutorials/tut0.html#step-2-install-postgrest). Далее речь будет идти только для Windows.

## 3.2 Настройка конфигурации PostgREST
Убедиться, что включено отображение расширений файлов.
![alt text](images_md/image-2.png)

В той же папке с `postgrest.exe` создать файл конфигурации `postgrest.conf`.

В самом файле указаны следующие настройки:
```bash
server-host = "127.0.0.1"
server-port = 3000
db-uri = "postgres://postgres:PASSWORD@127.0.0.1:5432/app_web"
db-schemas   = "public"
db-anon-role = "anon"
jwt-secret   = "a60c74c2-6273-494f-b39e-8deb94567487"
openapi-mode = "ignore-privileges"
openapi-security-active = true
openapi-server-proxy-uri = "http://127.0.0.1:3000"
```

Строка подключения:
* `postgres:PASSWORD` - Пользователь postgres и пароль от БД
* `app_web` - Созданная БД для проекта
* `jwt-secret` - Сгенерированный ранее GUID

Токены должны совпадать с тем, что было в БД:

![alt text](images_md/image-26.png)

Исходный код созданных функций всегда можно посмотреть и изменить через программу подключения к БД, либо пересоздать функцию с назначением грантов:

![alt text](images_md/image-27.png)

## 3.3 Запуск PostgREST
Запускать можно из консоли:
1) Перейти в директорию при помощи cd 
2) Запустить `postgrest postgrest.conf`

Либо создать файл run.bat с командой `postgrest postgrest.conf` и запускать его.

![alt text](images_md/image-1.png)

![alt text](images_md/image-8.png)

## 3.4 Возможные ошибки при запуске 
Если возникает ошибка:

![alt text](images_md/image-3.png)

Значит неверно задан путь до библиотек ddl.

Решения:
### 3.4.1 Проверить в PATH путь до PostgreSQL
Нажать клавиши `Win + R` и ввести команду `sysdm.cpl`:

![alt text](images_md/image-4.png)

Открыть настройку переменных среды:

![alt text](images_md/image-5.png)

Проверяем Path для текущего пользователя и для всей системы:

![alt text](images_md/image-5.png)

Если среди списка нет пути до постгреса, то его необходимо прописать. Стандартный путь `C:\Program Files\PostgreSQL\` + `Версия\bin` .
Например для версии 19: `C:\Program Files\PostgreSQL\19\bin`.
Только в одном месте, например, в Path системных переменных.

![alt text](images_md/image-6.png)

### 3.4.2 Если до сих пор ошибка
Значит в Path может быть другой путь, который содержит библиотеки dll.
Тогда из папки bin PostgreSQL нужно скопировать все dll `lib*.dll` в папку с postgREST:

![alt text](images_md/image-7.png)

### 3.4.3 Ошибки Failed listening for database

![alt text](images_md/image-9.png)

1) Проверить строку подключения в конфиге, корректность логина и пароля до БД и название самой БД.
2) Проверить, что служба PostgreSQL запущена и сама СУБД работает (подключиться к ней через pgAdmin или dbeaver). 

### 3.4.4 Ошибка Windows defender
Разрешить выполнение:

![alt text](images_md/image-10.png)

# 4 Настройка OpenApi и Swagger

## 4.1 Схема OpenApi

Запустить PostgREST, открыть в браузере [http://127.0.0.1:3000](http://127.0.0.1:3000)

Должна открыться схема OpenApi в формате JSON:

![alt text](images_md/image-12.png)

При измененях прав, грантов и т.д. в БД лучше перезапускать PostgREST, изменения не подтягивается автоматически.

Либо выполнять в БД команду:
```sql
notify pgrst, 'reload schema';
```

## 4.2 Расширение Swagger

1) Установить Visual Studio Code, если еще не установлено [https://code.visualstudio.com/](https://code.visualstudio.com/)

2) Создать файл `swagger.json` (в любом месте), открыть его в VS Code

3) В расширениях VS Code установить `OpenAPI (Swagger) Editor`

![alt text](images_md/image-11.png)

5) Скопировать все содержимое JSON из браузера [http://127.0.0.1:3000](http://127.0.0.1:3000) в файл `swagger.json`, сохранить файл,  открыть Swagger, нажав по иконке в правом верхнем углу:

![alt text](images_md/image-13.png)

6) Должно открыться окно Swagger:

![alt text](images_md/image-15.png)

Если все команды SQL выполнены правильно и настройка конфигурации `postgrest.conf` верная, то мы увидим следующий набор доступов:
* Introspection - возвращает актуальную схему openApi, генерируется автоматически
* 4 метода с полным CRUD для каждой созданной вами таблицы
* rpc/login для ввода логина и пароля и выдачи JWT токена
* rpc/me для проверки JWT токена и выдачи информации по сессии 

# 5 Тестирование API при помощи Swagger

Еще до написания части frontend можно тестировать API через Swagger.

Для выполения команд необходимо развернуть требуемую ссылку и нажать `
Try it out`

![alt text](images_md/image-16.png)

Полная документация Postgrest: [https://docs.postgrest.org/en/v16/references/api.html](https://docs.postgrest.org/en/v16/references/api.html)

Далее рассмотрим лишь некоторые возможности, но возможности программы довольно гибкие.

## 5.1 Получение JWT
Если мы попробуем получить список справочной таблицы:

![alt text](images_md/image-17.png)

То возникнет ошибка доступа:

![alt text](images_md/image-18.png)

```json
{
  "code": "42501",
  "details": null,
  "hint": null,
  "message": "нет доступа к таблице groups"
}
```

Это просходит потому, что требуется header авторизации. Такая ошибка будет для любой таблицы и любого метода. Для получения токена выполним удаленную процедуру login для обычного пользователя:

![alt text](images_md/image-19.png)

Не перепутать местами логин и пароль!

Если логин и пароль верные - вернется JWT токен

![alt text](images_md/image-20.png)

Для примера:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJyb2xlIiA6ICJhcHBfdXNlciIsICJyb2xlTmFtZSIgOiAi0J_QvtC70YzQt9C-0LLQsNGC0LXQu9GMIiwgImlzQWRtaW4iIDogZmFsc2UsICJsb2dpbiIgOiAidXNlcjEiLCAibmFtZSIgOiAi0JjQstCw0L3QvtCyIiwgImV4cCIgOiAxNzk2MDk4NTY5fQ.iwO7As6hfmBOIQSBFn_aJ3zjD4Ia617XloJX5ZDzrq4"
}
```

Иначе будет:
```json
{
  "code": "28000",
  "details": null,
  "hint": null,
  "message": "Неверный логин или пароль"
}
```

Далее полученный токен необходимо подставить в форму авторизации Swagger. Сам заголовок строится по принципу `bearer токен`.

Копируем JWT токен (без двойных кавычек), нажимаем на кнопку аутентификации в самом верху формы:

![alt text](images_md/image-21.png)

Пишем bearer, пробел и вставляем полученный токен, нажимаем авторизоваться:

![alt text](images_md/image-22.png)

![alt text](images_md/image-23.png)

После этого в каждый запрос будет добавлен заголовок `Authorization: bearer токен`.

Выполняем GET запрос к справочной табилце еще раз, ответ будет 200, будет возвращен массив данных:

![alt text](images_md/image-24.png)

Сам JWT токен можно проверить на [https://www.jwt.io/](https://www.jwt.io/).

Вставляем токен и смотрим на содержимое:

![alt text](images_md/image-25.png)

Данные сопадают с тем, что мы формируем в БД.

## 5.2 Выполнение CRUD для основной таблицы

### 5.2.1 POST. Создание записи

Открываем POST:

![alt text](images_md/image-29.png)

Поле `id` не нужно - убираем. Создаем запись, которая не нарушает проверки:
```json
{
  "group_id": 1,
  "hobby_id": 1,
  "full_name": "Студент Первый Тест",
  "birth_date": "2000-01-02",
  "coursework": "Работа 1"
}
```

В заголовке `Prefer` выберем значение `Prefer: return=representation`, чтобы увидеть Id созданной записи:

![alt text](images_md/image-30.png)

В ответ придет:
```json
[
  {
    "id": 3,
    "group_id": 1,
    "hobby_id": 1,
    "full_name": "Студент Первый Тест",
    "birth_date": "2000-01-02",
    "coursework": "Работа 1"
  }
]
```

Если выполнить еще раз, то будет ошибка нарушения ключа уникальности:
```json
{
  "code": "23505",
  "details": "Ключ \"(upper(full_name::text), birth_date)=(СТУДЕНТ ПЕРВЫЙ ТЕСТ, 2000-01-02)\" уже существует.",
  "hint": null,
  "message": "повторяющееся значение ключа нарушает ограничение уникальности \"students_full_name_birth_date_uidx\""
}
```

Это происходит, так как в требованиях к проекту было сказано создать ключ уникальности. Для таблицы создан:
```sql
create unique index students_full_name_birth_date_uidx on public.students(upper(full_name), birth_date);
```

Попробуем создать запись, которая нарушет checks, например для num было создано:
```sql
 check (birth_date >= to_date('1990-01-01', 'YYYY-MM-DD'))
```
Зададим значение `"birth_date": "1970-01-01"`, будет ошибка:
```json
{
  "code": "23514",
  "details": "Ошибочная строка содержит (5, 1, 1, Студент Второй Тест, 1970-01-01, Работа 1).",
  "hint": null,
  "message": "новая строка в отношении \"students\" нарушает ограничение-проверку \"students_birth_date_check\""
}
```

### 5.2.2 GET. Чтение списка
Для получения списка с дочерними таблицами по внешним ключам (аналог join) удобно использовать ключ `select` в параметрах GET-запроса со значением:
```
*,groups(*),hobbies(*)
```

\* означает все поля из основной таблицы, через запяную все зависимые таблицы.

![alt text](images_md/image-28.png)

Полный путь секции параметров будет:
```
?select=*,unit_dict(*),producer_dict(*)
```

Будет получен массив из всех имеющихся записей с вложенными в них моделями справочных табилц:
```json
[
  {
    "id": 3,
    "group_id": 1,
    "hobby_id": 1,
    "full_name": "Студент Первый Тест",
    "birth_date": "2000-01-02",
    "coursework": "Работа 1",
    "groups": {
      "id": 1,
      "name": "ЕТ-202"
    },
    "hobbies": {
      "id": 1,
      "name": "Тестирование"
    }
  },
  {
    "id": 6,
    "group_id": 2,
    "hobby_id": 2,
    "full_name": "Студент Второй Тест",
    "birth_date": "19950-01-01",
    "coursework": "Работа 1",
    "groups": {
      "id": 2,
      "name": "ЕТ-203"
    },
    "hobbies": {
      "id": 2,
      "name": "Фронтенд"
    }
  }
]
```

Если внешний ключ таблицы может быть null, то и во вложенной модели будет null.

Можно подставлять разные параметры сортировки, пагинации, фильтрации и так далее.
Для получения общего кол-ва всех записей использется заголовок
```
Prefer: count=exact
```
Тогда в заголоке ответа будет содержаться информация о всех записях.

### 5.2.3 GET. Чтение одной конкретной записи

Для получения по id можно воспользоваться конструкцией `eq.` + id для ключа `id`. Например, для получения записи с id = 4:

![alt text](images_md/image-31.png)

Тогда придет массив из одной записи с или пустой массив, если запись не найдена

### 5.2.4 PATCH. Обновление записи

Если не указать параметры фильтрации, то будут обновлены все записи (если позволит ключ уникальности)! Подход аналогично GET через `eq`. Можно выставить  `Prefer: return=representation`, чтобы сразу получить обновленную запись. Поле id из тела удалить:

![alt text](images_md/image-34.png)

![alt text](images_md/image-35.png)

Можно проверить в БД, что все изменилось:
```sql
select t.full_name,
       g."name",
       h."name" 
  from students t
       join groups g on g.id = t.group_id  
       join hobbies h on h.id = t.hobby_id 
 where t.id = 3
 ```

 ![alt text](images_md/image-36.png)

### 5.2.5 DELETE. Удаление записи

Если не указать параметры фильтрации, то будут удалены все записи! Подход аналогично GET через `eq`. Можно выставить  `Prefer: return=representation`, чтобы получить список удаленных записей:

![alt text](images_md/image-32.png)

Ответ:

![alt text](images_md/image-33.png)

Если записи по id не найдены, массив будет пустой, но ответ все равно 200.

Если надо удалить несколько строк разом можно использовать `in.(1,2,3)`.

## 5.3 Получение списка пользователей из-под администратора

Если мы попробуем изменить или удалить справочную табилцу из под пользователя, то получим ошибку доступа 403, несмотря на наличие JWT:

![alt text](images_md/image-37.png)

Для получения доступа выполним login под администратором. Для примера :
```json
{
  "password": "admin1234",
  "username": "user2"
}
```

В ответе:

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJyb2xlIiA6ICJhcHBfYWRtaW4iLCAicm9sZU5hbWUiIDogItCQ0LTQvNC40L3QuNGB0YLRgNCw0YLQvtGAIiwgImlzQWRtaW4iIDogdHJ1ZSwgImxvZ2luIiA6ICJ1c2VyMiIsICJuYW1lIiA6ICLQn9C10YLRgNC-0LIiLCAiZXhwIiA6IDE3OTYxMDExMzd9.DZUn7ini--wcvjDStQ_AbaM8WmpxRqK0dzSnPBN18-4"
}
```

Далее разлогиниваемся:

![alt text](images_md/image-38.png)

Копируем токен и вставляем с `bearer`:

![alt text](images_md/image-39.png)

После Authorize нажать close, повторно Logout не нужно.

Снова выполняем DELETE:

![alt text](images_md/image-40.png)

Все остальные запросы к таблицам должны работать как раньше. 

## 5.4 Формат ошибкок

При возникновении ошибок приходит json из 4 полей:
```json
{
  "code": "28000",
  "details": null,
  "hint": null,
  "message": "Сообщение об ошибке"
}
```

Поля `code` и `message` обычно заполнены, `details` реже. Если значения не указаны возвращается null.

При этом код HTTP при этом тоже содержит ошибку, обычно это клиентские ошибки 400, 401, 403


# 6 Запуск шаблона React
Инструкция для локального запуска на Windows x64. Данные хранятся в PostgreSQL, PostgREST предоставляет к ним HTTP API, а Vite запускает веб-интерфейс. Для работы приложения нужны все три процесса. Запуск на mac/Linux выполняется аналогично.

Шаблон расположен в папке Frontend. Можно скачать в виде архива, можно склонировать через Git.


## 6.1 Установка завимимостей

**При первом запуске установите зависимости командой `npm i`.** Откройте второе окно PowerShell или cmd, перейдите в папку с `package.json` и выполните `npm i`, например:

```powershell
cd "C:\web-course\frontend"
npm i
```

Если распаковали проект в другую папку, укажите её путь в команде `cd`. Команда `npm i` (сокращение от `npm install`) скачает React, Vite и остальные пакеты в папку `node_modules`. Дождитесь завершения установки: в окне снова появится приглашение PowerShell. Если Windows сообщает, что выполнение `npm.ps1` запрещено, используйте `npm.cmd i` и далее пишите `npm.cmd` вместо `npm`.

## 6.2 Запуск сборки и сервера

В консоли:
```powershell
npm run dev
```

После проверки кода и форматирования Vite напечатает адрес в строке **Local**. Оставьте окно открытым и перейдите по этому адресу в браузере — обычно это [http://localhost:5173](http://localhost:5173). Если порт занят, Vite покажет другой адрес. При первом открытии появится форма **«Авторизация»**.

![alt text](images_md/image-41.png)

В этом примере Vite запустился на порту `5175`. Откройте адрес из своей строки **Local**.

## 6.3 Проверка работоспособности шаблона

Необходимо запустить PostgREST.

В файле `src/utils/api/api.js` строка подключения должна совпадать с тем портом, где запущен PostgREST:
```js
export const apiAddress = "http://127.0.0.1:3000";
```

![alt text](images_md/image-44.png)

В готовом примере таблицы после инициализации пусты. У каждого студента должны быть группа и увлечение, поэтому при первом запуске удобно сначала зайти администратором.

1. **Вход администратора.** Введите значения погина и пароля пользователя с ролью администратора и нажмите **«Войти»**. Для неизменённого примера это `user1` / `admin1234` (проверить раскладку клавиатуры). В шапке рядом с логином появится пометка «администратор».

    Если возникает ошибка "Failed to fetch", нужно проверить запущен ли PostgREST, совпадают ли порты и совпадат ли API процедур PostgreSQL и ваших api в проекте. 

    ![alt text](images_md/image-45.png)

2. Нажмите **«Администрирование»**. В левой колонке выберите **«Группы»**, в средней нажмите **«+»**. Введите, например, `ЕТ-212` и нажмите **«Сохранить»**. Таким же способом добавьте в **«Увлечения»** значение `Шахматы`. Справа можно отредактировать выбранное значение.

    ![alt text](images_md/image-42.png)

3. **Вход пользователя.** Нажмите **«Выйти»**. В форме авторизации введите `username` и `password` из результата SQL. Для неизменённого примера это `user1` / `1234`. Нажмите **«Войти»**. В шапке отобразится роль «пользователь».
4. На главной странице нажмите **«+»** рядом с заголовком списка студентов. Укажите имя и фамилию, дату рождения, выберите созданные группу и увлечение, заполните тему дипломной работы и нажмите **«Сохранить»**. Обновите страницу: запись должна остаться в списке.

    ![alt text](images_md/image-43.png)

5. Чтобы проверить ограничение прав, под обычным пользователем откройте `/admin` по адресу своего фронтенда. Приложение покажет страницу **403** со ссылкой на главную.

## 6.4 Повторный запуск и остановка

Для остановки нажмите **Ctrl+C** . Записи сохраняются в PostgreSQL. В следующий раз убедитесь, что служба PostgreSQL запущена, выполните сохранённую команду PostgREST в первом окне, а во втором из папки проекта — `npm run dev`. Повторите `npm i`, если скачали новую копию проекта, изменились зависимости или была удалена папка `node_modules`.

В проекте настроена проверка линтера и код стайла. Если при запуске npm run dev возникают ошибки, то можно выполнить npm run fix, некоторые ошибки (в основном код стайл) будут исправлены автоматически.

Например, мы написали неправильный отступ:

![alt text](images_md/image-46.png)

И собираемся запустить проект, но получаем ошибку:
```powershell
> npm run dev

> frontend@0.0.0 predev
> npm run check


> frontend@0.0.0 check
> npm run lint && npm run format:check


> frontend@0.0.0 lint
> oxlint --deny-warnings

Found 0 warnings and 0 errors.
Finished in 361ms on 29 files with 157 rules using 12 threads.

> frontend@0.0.0 format:check
> prettier . --check

Checking formatting...
[warn] src/utils/api/me.js
[warn] Code style issues found in the above file. Run Prettier with --write to fix.
```

Ошибка говорит, что в файле `[warn] src/utils/api/me.js` есть код, нарушающий правила.

Просто выполняем `npm run fix`:
```powershell
npm run fix

> frontend@0.0.0 fix
> npm run lint:fix && npm run format


> frontend@0.0.0 lint:fix
> oxlint --fix

Found 0 warnings and 0 errors.
Finished in 353ms on 29 files with 157 rules using 12 threads.

> frontend@0.0.0 format
> prettier . --write

.oxlintrc.json 20ms (unchanged)
.prettierrc.json 2ms (unchanged)
index.html 25ms (unchanged)
package-lock.json 38ms (unchanged)
package.json 3ms (unchanged)
README.md 103ms (unchanged)
src/App.jsx 33ms (unchanged)
src/components/Button/Button.jsx 13ms (unchanged)
src/components/Button/styles.css 25ms (unchanged)
src/components/Card/Card.jsx 4ms (unchanged)
src/components/Card/styles.css 2ms (unchanged)
src/components/EditPanel/EditPanel.jsx 7ms (unchanged)
src/components/EditPanel/styles.css 3ms (unchanged)
src/components/Footer/Footer.jsx 3ms (unchanged)
src/components/Footer/styles.css 3ms (unchanged)
src/components/Header/Header.jsx 11ms (unchanged)
src/components/Header/styles.css 3ms (unchanged)
src/components/Label/Label.jsx 3ms (unchanged)
src/components/Label/styles.css 1ms (unchanged)
src/components/Modal/Modal.jsx 3ms (unchanged)
src/components/Modal/styles.css 3ms (unchanged)
src/components/PageLayout/PageLayout.jsx 5ms (unchanged)
src/components/PageLayout/styles.css 3ms (unchanged)
src/components/SelectTable/SelectTable.jsx 8ms (unchanged)
src/components/SelectTable/styles.css 3ms (unchanged)
src/components/StudentForm/StudentForm.jsx 14ms (unchanged)
src/components/StudentForm/styles.css 1ms (unchanged)
src/guards/AdminRequired.jsx 5ms (unchanged)
src/guards/AuthRequired.jsx 3ms (unchanged)
src/main.css 2ms (unchanged)
src/main.jsx 3ms (unchanged)
src/pages/AdministrationPage/AdministrationPage.jsx 13ms (unchanged)
src/pages/AdministrationPage/DictionaryValues.jsx 8ms (unchanged)
src/pages/AdministrationPage/EditDictionaryValue.jsx 7ms (unchanged)
src/pages/AdministrationPage/styles.css 1ms (unchanged)
src/pages/IndexPage/EditStudent.jsx 9ms (unchanged)
src/pages/IndexPage/IndexPage.jsx 22ms (unchanged)
src/pages/IndexPage/StudentFilters.jsx 5ms (unchanged)
src/pages/IndexPage/styles.css 3ms (unchanged)
src/pages/LoginPage/LoginPage.jsx 11ms (unchanged)
src/pages/LoginPage/styles.css 3ms (unchanged)
src/pages/NoPermissionPage/NoPermissionPage.jsx 2ms (unchanged)
src/pages/NoPermissionPage/styles.css 1ms (unchanged)
src/pages/Page404/Page404.jsx 2ms (unchanged)
src/pages/Page404/styles.css 1ms (unchanged)
src/utils/api/api.js 6ms (unchanged)
src/utils/api/dictionaries.js 6ms (unchanged)
src/utils/api/me.js 5ms
src/utils/api/students.js 17ms (unchanged)
src/utils/date.js 2ms (unchanged)
vite.config.js 4ms (unchanged)
```

Произойдет автоматическое исправление:

![alt text](images_md/image-47.png)

После этого команда запуска будет выполнена успшено:
```powershell
> npm run dev

> frontend@0.0.0 predev
> npm run check


> frontend@0.0.0 check
> npm run lint && npm run format:check


> frontend@0.0.0 lint
> oxlint --deny-warnings

Found 0 warnings and 0 errors.
Finished in 370ms on 29 files with 157 rules using 12 threads.

> frontend@0.0.0 format:check
> prettier . --check

Checking formatting...
All matched files use Prettier code style!

> frontend@0.0.0 dev
> vite


  VITE v8.4.0  ready in 469 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

## 6.5 Команды фронтенда

Выполняйте команды в папке с [package.json](package.json). После правок удобно запустить `npm run check`: если есть замечания, терминал покажет файлы, которые нужно поправить.

| Команда                | Когда использовать и что произойдёт                                                                                                                                                 |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `npm run dev`          | Во время разработки. Запускает Vite и обновляет страницу в браузере при сохранении изменений.                                                                                       |
| `npm run build`        | Для подготовки сборки. Vite собирает HTML, CSS, JavaScript и остальные ресурсы приложения в папку `dist`.                                                                           |
| `npm run preview`      | После `build`. Запускает локальный сервер для просмотра содержимого `dist`. После изменений в исходниках повторите сборку. Для входа и работы с данными нужен запущенный PostgREST. |
| `npm run lint`         | Проверяет код с помощью Oxlint. Выводит найденные проблемы и их расположение. Даже предупреждение приводит к ошибке проверки.                                                       |
| `npm run lint:fix`     | Исправляет в файлах замечания, для которых у Oxlint есть автоматическое исправление. Оставшиеся замечания исправьте вручную.                                                        |
| `npm run format:check` | Проверяет форматирование с помощью Prettier и перечисляет файлы, которые нужно отформатировать.                                                                                     |
| `npm run format`       | Применяет форматирование Prettier к файлам проекта и записывает изменения на диск.                                                                                                  |
| `npm run check`        | Выполняет `lint`, затем при успехе — `format:check`. Обе проверки только читают файлы.                                                                                              |
| `npm run fix`          | Выполняет `lint:fix`, затем при успехе — `format`. Может изменить несколько файлов. После выполнения проверьте изменения и повторите `npm run check`.                               |
| `npm run predev`       | npm автоматически вызывает этот скрипт перед `dev`. Он выполняет `check`. Если проверка завершится ошибкой, сервер разработки не запустится.                                        |
| `npm run prebuild`     | npm автоматически вызывает этот скрипт перед `build`. Он выполняет `check` и допускает сборку только после успешной проверки.                                                       |

## 6.6 Если что-то не запускается

| Что вы видите                                                            | Что проверить                                                                                                                                                                                                          |
| ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PowerShell не находит `node` или `npm.cmd`                               | После установки Node.js откройте новое окно PowerShell и повторите проверку версии.                                                                                                                                    |
| npm сообщает, что не найден `package.json`                               | Выполните `dir package.json`. Если файла нет, перейдите в распакованную папку проекта.                                                                                                                                 |
| pgAdmin не подключается к серверу                                        | В Windows откройте **Службы**, проверьте службу PostgreSQL и порт установки. При подключении используйте пользователя `postgres` и его пароль.                                                                         |
| При выполнении SQL появилось `already exists`                            | Проверьте выбранную базу. Для уже подготовленной используйте сохранённую команду запуска. Для отдельного нового стенда создайте другую пустую базу.                                                                    |
| Форма входа показывает `Failed to fetch`                                 | Проверьте первое окно PowerShell. В другом окне выполните `Test-NetConnection 127.0.0.1 -Port 3001`. Ожидается `TcpTestSucceeded : True`. Если меняли порт API, укажите тот же адрес в [api.js](src/utils/api/api.js). |
| Появилась ошибка логина или пароля                                       | Сверьте пару для выбранной роли с **Data Output**. Если пароль в SQL был пустым, используйте сгенерированный пароль из результата.                                                                                     |
| Страница открылась, но в форме студента пустые списки                    | Войдите администратором и добавьте хотя бы по одному значению в оба словаря.                                                                                                                                           |
| После замены схемы API сообщает об отсутствующей таблице, поле или связи | Сверьте имена в запросах фронтенда с таблицами и внешними ключами в `public`. При ошибке доступа проверьте права на таблицу и её последовательность.                                                                   |
