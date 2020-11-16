# HTML
* GET /StaticPagesController#root

# HTML
* (11/22)
# API
## users
* `POST /api/users` - Sign Up
## sessions
* `POST /api/session` - Log In
* `DELETE /api/session` - Log Out
## stocks
* `GET /api/stocks/ticker_symbol` - Page showing stock details
## transactions
* `GET /api/transactions/current_user` - Pull the user's transaction history
* `POST /api/transactions/current_user`- Create (BUY and SELL) transactions
## watchlist

* `GET /api/watchlists/ticker_symbol` - Retrieve user's watch list
* `POST /api//watchlists/ticker_symbol` - Pin stock to watch list
* * DELETE /api/watchlists/ticker_symbol - Remove stock from watch list