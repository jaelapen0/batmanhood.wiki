# users
| column name| data type | details |
| -----------|-----------|---------|
| id         | integer| not null, primary key|
| username | string | not null, indexed, unique|
| first name | string | not null|
| last name | string| not null|
|session_token| string | not null, indexed , unique|
|password digest| string| not null|
|t.timestamps| datetime | not null|

# stocks
| column name| data type | details |
| -----------|-----------|---------|
| id         | integer| not null, primary key|
| stockname | string | not null|
| ticker symbol | string | not null|
| price | decimal| not null|


# watchlist
| column name| data type | details |
| -----------|-----------|---------|
| id         | integer| not null, primary key|
| user_id | integer | not null, foreign_key|
| stock_id | integer | not null, foreign_key|


# transactions
| column name| data type | details |
| -----------|-----------|---------|
| id         | integer| not null, primary key|
| user_id | integer | not null, foreign_key|
| stock_id | integer | not null, foreign_key|
| transaction_type | string | not null|
| shares quantity | integer | not null|
|transaction cost| decimal| |not null|
| is_completed | boolean| not null, default: false|
