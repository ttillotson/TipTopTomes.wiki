# Routes
---
## Frontend Routes
  |Route                    | Description             |
  |:----------------------- | -----------------------:|
  | `/`                     | Splash Page: Logged Out |
  | `/home`                 | Splash Page: Logged In  |
  | `/users/new`            | Sign Up Page            |
  | `/session/new`          | Sign In Page            |
  | `/bookshelf/:userId`    | Combined bookshelf      |
  | `/bookshelf/:userId/:id`| Individual bookshelves  |
  | `/books`                | Books Index             |
  | `/books/:id`            | Individual Books        |
---
## Backend API Routes

### user
  | Request   |                 Route|    Description |
  |:----------|---------------------:|---------------:|
  | `POST`    |          `/api/users`|        Sign Up |
  | `DELETE`  | `/api/users/:user_id`| Delete Account |
  + The typical show page will be a given users collection where you can then navigate to other shelves
  
### books
  | Request |            Route| Description |
  |:--------|----------------:|------------:|
  | `GET`   |     `/api/books`| Books Index |
  | `GET`   | `/api/books/:id`|  Books Show |

### bookshelves
  | Request    |                                Route|                   Description |
  |:-----------|------------------------------------:|------------------------------:|
  | `GET`      |          `/api/bookshelves/:user_id`| Bookshelf Combined/"My Books" |
  | `GET`      |      `/api/bookshelves/:user_id/:id`|                Bookshelf Show |
  | `POST`     |                   `/api/bookshelves`|              Bookshelf Create |
  | `PATCH`    | `/api/bookshelves/:user_id/:id/edit`|              Bookshelf Update |
  | `DESTROY`  |      `/api/bookshelves/:user_id/:id`|             Bookshelf Destroy |
  + Edit will be done by clicking a remove button at the edge of each BookIndexItem

### reviews
  | Request    |                             Route|     Description |
  |:-----------|---------------------------------:|----------------:|
  | `POST`     |     `/api/books/:book_id/reviews`|   Review Create |
  | `PATCH`    | `/api/books/:book_id/reviews/:id`|   Review Update |
  | `DELETE`   | `/api/books/:book_id/reviews/:id`|  Review Destroy |

### session
  | Request    |          Route|     Description |
  |:-----------|--------------:|----------------:|
  | `POST`     | `/api/session`|  Session Create |
  | `DELETE`   | `/api/session`| Session Destroy |