## API Endpoints

### users
* `GET /api/users/current` - get current session user info
* `POST /api/users/login` - log in
* `POST /api/users/register` - sign up
* `POST /api/users/upload` - upload profile pic
* `PATCH /api/users/completeRecipe` - log completed recipe to user record

### recipes
* `GET /api/recipes/randomRecipes` - get random collection of recipes
* `GET /api/recipes/:id` - get particular recipe info
* `GET /api/recipes/` - get all recipes that meet filter criteria

### generateDavinci
* `POST /api/generateDavinci/` - get OpenAI response for recipe assistant

### generateTurbo
* `POST /api/generateTurbo/` - get OpenAI response for 'what to cook' splash page assistant

### search
* `GET /api/search/` - get recipes meeting search criteria

### reviews
* `GET /api/reviews/` - get all reviews
* `GET /api/reviews/user/:userId` - get all reviews written by specific user
* `GET /api/reviews/recipe/:recipeId` - get all reviews written for a specific recipe
* `GET /api/reviews/:id` - get specific review
* `POST /api/reviews/` - create review
* `PUT /api/reviews/:reviewId` - update specific review
* `DELETE /api/reviews/:reviewId` - delete specific review

### favorites
* `GET /api/favorite/` - get favorites for current user
* `POST /api/favorites/` - create favorite
* `DELETE /api/favorites/:favoriteId` - delete favorite