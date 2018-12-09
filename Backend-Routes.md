## HTML
- `GET / StaticPagesController#root`

## API Endpoints

### `USERS`
- `POST /api/users` - Create new users
- `GET /api/users/:id` - Gets user's rental information

### `SESSION`
- `POST /api/session` - Log in
- `DELETE /api/session` - Log out

### `CARS`
- `GET /api/cars` - Get list of all cars 
- `GET /api/cars/:id` - Displays single car
- `POST /api/cars` - Create a car listing
- `PATCH /api/cars/:id` - Edit a car listing
- `DELETE /api/cars/:id` - Remove car listing

### `RENTALS`
- `GET /api/rentals` - Gets all rentals relevant to user 
- `POST /api/cars/:id/rentals` - Rent a car
- `PATCH /api/rentals/:id` - Edit a rental
- `DELETE /api/rentals/:id` - Cancel rental

### `REVIEWS`
- `GET /api/reviews` - Returns relevent reviews (filtered by car) 
- `POST /api/cars/:id/reviews` - Create review for car
- `PATCH /api/cars/:id/reviews` - Edit review
- `DELETE /api/cars/:id/reviews` - Delete review


