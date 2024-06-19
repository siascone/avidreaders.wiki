# Backend Routes

## HTML 

- `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`

- `GET /api/users` - return the user information and associated book data
- `POST /api/users` - sign up

### `session`

- `GET /api/session` - restore session
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `books`

- `GET /api/books` - return a list of books
- `GET /api/books/:id` - return a book's data

### `authors`

- `GET /api/authors` - return a list of authors for search feature
- `GET /api/authors/:id` - return an author's data

### `readers_books`

- `POST /api/readers_books` - add a book to a reader's list of books
- `PATCH /api/readers_books/:id` - edit a book's status on a reader's list of books
- `DELETE /api/readers_books/:id` - remove a book from a reader's list of books

### `reviews`

- `POST /api/reviews` - add a review
- `PATCH /api/reviews/:id` - edit a review
- `DELETE /api/reviews/:id` - remove a review
- `GET /api/reviews/:id` - return a review
