# SQL-таблицы

## users

Пользователи системы.

| field             | type                       | description                    |
|-------------------|----------------------------|--------------------------------|
| `id`              | `UNSIGNED BIGINT NOT NULL` | ID пользователя                |
| `login`           | `VARCHAR`                  | логин                          |
| `email`           | `VARCHAR`                  | электропочта                   |
| `password`        | `VARCHAR`                  | солёный MD5 пароля             |
| `date_registered` | `UNSIGNED BIGINT`          | timestamp регистрации          |
| `date_active`     | `UNSIGNED BIGINT`          | timestamp последней активности |
| `group`           | `TINYINT`                  | ID группы прав (→ `access/id`) |

**TODO (потом)**: порешить что-то с кровавой модерацией и/или рейтингами пользователей.


## access

Соответствие групп прав.

| field    | type                       | description                    |
|----------|----------------------------|--------------------------------|
| `id`     | `TINYINT NOT NULL` | ID группы прав                 |
| `title`  | `VARCHAR`                  | Название группы                |
| `rules`  | `VARCHAR`                  | JSON с kv-списком прав доступа |


## access_rules

Возможные права доступа. KV-таблица.

| field    | type                       | description                    |
|----------|----------------------------|--------------------------------|
| `id`     | `UNSIGNED BIGINT NOT NULL` | ID права                       |
| `key`    | `VARCHAR`                  | Ключ права                     |
| `value`  | `VARCHAR`                  | Описание права                 |


## titles

Элементы БД с анимой.

| field    | type                       | description     |
|----------|----------------------------|-----------------|
| `id`     | `UNSIGNED BIGINT NOT NULL` | ID тайтла       |
| `title`  | `VARCHAR`                  | Название тайтла |

**TODO (потом)**: дописать соответствующий блок ТЗ и, исходя из него, структуру.


## translations

Переводы.

| field         | type                       | description                                  |
|---------------|----------------------------|----------------------------------------------|
| `id`          | `UNSIGNED BIGINT NOT NULL` | ID перевода                                  |
| `title_id`    | `UNSIGNED BIGINT`          | ID тайтла, который переводим (→ `titles/id`) |
| `owner_id`    | `UNSIGNED BIGING`          | ID владельца перевода (→ `users/id`)         |
| `shown_title` | `VARCHAR`                  | Отображаемый заголовок перевода              |


## translators

Дополнительные переводчики в каждом переводе.

| field            | type                           | description                       |
|------------------|--------------------------------|-----------------------------------|
| `id`             | `UNSIGNED BIGINT NOT NULL`     | ID связи                          |
| `translation_id` | `UNSIGNED BIGINT`              | ID перевода (→ `translations/id`) |
| `user_id`        | `UNSIGNED BIGINT`              | ID пользователя (→ `users/id`)    |
| `access_level`   | `ENUM ('moderator', 'editor')` | Уровень доступа к переводу        |


## items

Элементы перевода

| field            | type                           | description                               |
|------------------|--------------------------------|-------------------------------------------|
| `id`             | `UNSIGNED BIGINT NOT NULL`     | ID элемента перевода                      |
| `translation_id` | `UNSIGNED BIGINT`              | ID перевода (→ `translations/id`)         |
| `caption`        | `VARCHAR`                      | Название элемента (например, номер серии) |


## files

Файлы в элементах перевода

| field            | type                           | description                         |
|------------------|--------------------------------|-------------------------------------|
| `id`             | `UNSIGNED BIGINT NOT NULL`     | ID файла                            |
| `translation_id` | `UNSIGNED BIGINT`              | ID элемента перевода (→ `items/id`) |
| `mimetype`       | `VARCHAR`                      | MIME-тип файла                      |
| `file`           | `VARCHAR`                      | Ссылка на элемент в CouchDB         |
| `date_created`   | `UNSIGNED BIGINT`              | Timestamp создания файла            |
| `date_modified`  | `UNSIGNED BIGINT`              | Timestamp последней правки файла    |

**TODO (потом)**: обсудить, какие ещё метаданные о файлах нам нужны


## updates

«Пулл-реквесты».

| field            | type                                      | description                                       |
|------------------|-------------------------------------------|---------------------------------------------------|
| `id`             | `UNSIGNED BIGINT NOT NULL`                | ID аплейта                                        |
| `file_id`        | `UNSIGNED BIGINT`                         | ID файла, который хочется изменить (→ `files/id`) |
| `date_created`   | `UNSIGNED BIGING`                         | Timestamp даты создания апдейта                   |
| `diff`           | `VARCHAR`                                 | Изменения                                         |
| `state`          | `ENUM ('opened', 'rejected', 'approved')` | Состояние апдейта (открыт/принят/отклонён)        |

**TODO (потом)**: придумать удобный интерфейс для работы с пулл-реквестами, это почти наверняка доработок в БД потребует.


## comments

Весь публичный флуд.

| field          | type                                                       | description                                                    |
|----------------|------------------------------------------------------------|----------------------------------------------------------------|
| `id`           | `UNSIGNED BIGINT NOT NULL`                                 | ID комментария                                                 |
| `user_id`      | `UNSIGNED INT`                                             | Автор комментария (→ `users/id`)                               |
| `parent_id`    | `UNSIGNED INT`                                             | ID родительского комментария; если создание нового треда, то 0 |
| `type`         | `ENUM ('title', 'translation', 'item', 'update', 'forum')` | Тип комментария (к тайтлу, переводу, серии или на форуме)      |
| `type_elem_id` | `UNSIGNED INT`                                             | ID элемента (тайтла/серии/етц), к которому комментарий         |
| `text`         | `VARCHAR`                                                  | Собственно, текст                                              |
