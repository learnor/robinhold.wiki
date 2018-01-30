## HTML
 - `GET /` `StaticPagesController#root`

## API Endpoints
 ### `users` ###
  - `GET /api/users` - return the user information for the User Search feature
  - `POST /api/users` - sign up
 ### `session` ###
  - `POST /api/session` - log in
  - `DELETE /api/session` - log out
 ### `companies` ###
  - `GET /api/companies/:id` - returns company
  - `GET /api/companies/` - returns all compnaies
 ### `stocks` ###
  - `GET /api/users/:id/shares` - returns all current users shares
  - `POST /api/stocks` - user buys shares of a company they currently don't have any shares of
  - `GET /api/stocks/:id` - get stock information
  - `PATCH /api/stocks/:id` - user updates quantity of shares holding
  - `DELETE /api/stocks/:id` - user sell all shares of one company
 ### `watchlist` ###
  - `POST /api/watchlist` - user add company to watchlist
  - `DELETE /api/watchlist/:id` - user "unfollows" a company

## Frontend Routes
 - `/login`
 - `/signup`
 - `/home` - stock feed
 - `/companies/:id` company profile
 - `/account` - account profile