![Database Schema](https://cdn.discordapp.com/attachments/905951548281081866/907325880395763813/Untitled_1.png)

Query to obtain all user transactions
GET /transactions/:user_id
POST to transactions table
POST /transactions

Query crypto price
GET /crypto/:id

Query users purchased crypto
GET /user/:user_id/watchlist
DELETE /user/:user_id/:crypto_id

GET /crypto/:id
name, symbol, price

POST /transactions
HEADER: {'user_id','crypto_id', 'price','quantity','buy'}

GET /portfolio
POST /portfolio
PUT /portfolio

// (Say they want to cash in)
DELETE /portfolio/:crypto_id

Portfolio:
crypto_id, quantity, purchased_price

Portfolio.findByPk(crypto_id)
quantity, purchased_price;
Cryptocurrency.findByPk(crypto_id)
price;

assets = quantity * price; quantity * price - quantity * purchased_price;



