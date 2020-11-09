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
