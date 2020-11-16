# users
| column name| data type | details |
| -----------|-----------|---------|
| id         | integer| not null, primary key|
| username | string | not null, indexed, unique|
| first_name | string | not null|
| last_name | string| not null|
|session_token| string | not null, indexed , unique|
|password_digest| string| not null|
|created_at | datetime| not null|
|updated_at | datetime |not null|

# stocks
| column name| data type | details |
| -----------|-----------|---------|
| id         | integer| not null, primary key|
| stock_name | string | not null|
| ticker_symbol | string | not null|
| price | decimal| not null|
|created_at | datetime| not null|
|updated_at | datetime |not null|

# watchlist
| column name| data type | details |
| -----------|-----------|---------|
| id         | integer| not null, primary key|
| user_id | integer | not null, foreign_key|
| stock_id | integer | not null, foreign_key|
|created_at | datetime| not null|
|updated_at | datetime |not null|

# transactions
| column name| data type | details |
| -----------|-----------|---------|
| id         | integer| not null, primary key|
| `user_id` | integer | not null, foreign_key|
| `stock_id` | integer | not null, foreign_key|
| transaction_type | string | not null|
| shares_quantity | integer | not null|
|transaction_cost| decimal| |not null|
| is_completed | boolean| not null, default: false|
|created_at | datetime| not null|
|updated_at | datetime |not null|