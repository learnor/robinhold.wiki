user
---

| Column Name       | data type     | detail                   |
| ----------------- |:-------------:| -------------------------|
| `id`              | integer       | not null, primary key    |
| `username`        | string        | not null, indexed, unique|
| `email`           | string        | not null, indexed, unique|
| `password_digest` | string        | not null                 | 
| `session_token`   | string        | not null, indexed, unique|
| `image_url`       | string        |                          |
| `phone_number`    | string        |                          |
| `portfolio_value` | string        | not null                 | 
| `cash_value`      | string        | not null                 | 
| `created_at`      | datetime      | not null                 |
| `updated_at`      | datetime      | not null                 |


company
---

| Column Name       | data type     | detail                   |
| ----------------- |:-------------:| -------------------------|
| `id`              | integer       | not null, primary key    |
| `name`            | string        | not null, indexed        |
| `symbol`          | string        | not null, indexed        |
| `market_price`    | integer       | not null                 |


traded_stock
---

| Column Name       | data type     | detail                   |
| ----------------- |:-------------:| -------------------------|
| `id`              | integer       | not null, primary key    |
| `user_id`         | string        | not null, indexed        |
| `company_id`      | string        | not null, indexed        |
| `share_amount`    | integer       | not null                 |


watch_list
---
| Column Name       | data type     | detail                   |
| ----------------- |:-------------:| -------------------------|
| `id`              | integer       | not null, primary key    |
| `user_id`         | string        | not null, indexed        |
| `company_id`      | string        | not null, indexed        |

news_post
---

| Column Name       | data type     | detail                   |
| ----------------- |:-------------:| -------------------------|
| `id`              | integer       | not null, primary key    |
| `publisher`       | string        | not null, indexed        |
| `title`           | string        | not null                 |
| `body`            | text          | not null                 |
| `publish_date`    | datetime      | not null                 |
| `img_url`         | string        | not null                 |

