__1) Логическая модель БД__


Сущность | Таблица БД | Поле | Смысл поля | Тип данных
-- | -- | -- | -- | --
Пользователь | users | user_id | Уникальный идентификатор | BIGINT
... | ... | login | Логин пользователя | VARCHAR
... | ... | email | Почта пользователя | VARCHAR
... | ... | user_password | Пароль пользователя | VARCHAR
... | ... | username | Никнейм пользователя | VARCHAR
... | ... | gender | Гендер пользователя | VARCHAR
... | ... | about | Данные о пользователе | VARCHAR
... | ... | solved_tasks | Количество решенных задач пользователя | INTEGER
... | ... | photo | Фото пользователя | BLOB
... | ... | last_activity | Дата последней активности пользователя | TIMESTAMP
... | ... | is_admin | Является ли пользователь админом | BOOLEAN
... | ... | is_blocked | Заблокирован ли пользователь | BOOLEAN
... | ... | created_at | Дата создания аккаунта пользователя | TIMESTAMP
Сообщение | messages | message_id | Уникальный   идентификатор сообщения | BIGINT
... | ... | user_id | Уникальный   идентификатор отправителя сообщения | BIGINT
... | ... | content | Содержимое   сообщения | VARCHAR
... | ... | created_at | Дата   создания сообщения | TIMESTAMP
Пример | examples | example_id | Уникальный идентификатор примера | BIGINT
... | ... | user_id | Уникальный идентификатор создателя   примера | BIGINT
... | ... | content | Условие примера | VARCHAR
... | ... | result | Результат примера | VARCHAR
... | ... | created_at | Дата создания примера | TIMESTAMP

__2) ER-диаграмма БД__

![image](https://github.com/user-attachments/assets/971dd29d-cf2e-4073-a0b1-077668fd7743)
 