# HTML
* (11/22)
# API
## users
* `POST /api/users` - Sign Up
## sessions
* `POST /api/session` - Log In
* `DELETE /api/session` - Log Out
## stocks
* `GET /api/stocks/:stock_id `- Page showing stock details
## transactions
* `GET /api/transactions/user_id` - Pull the user's transaction history
* `POST /api/transactions/user_id `- Create (BUY and SELL) transactions
## watchlist

* `GET /api/watchlists/user_id` - Retrieve user's watch list
* `POST /api/user_id/watchlists/stock_id` - Pin stock to watch list
* * DELETE /api/user_id/watchlists/stock_id - Remove stock from watch list