# AirBnB API Documentation

This API allows you to perform various operations related to Users, Spots, Reviews, and Bookings.

## User
### CSRF Token (GET /csrf/token)
This route retrieves a CSRF token necessary for certain operations that modify data.

### Logout (POST /api/users/logout)
This route logs out the current user. Requires a CSRF token in the header.

### Get All Users (GET /api/users)
This route fetches all registered users from the system.

### Get Current User (GET /api/users/current-user)
This route fetches information about the currently authenticated user.

### Signup User (POST /api/users)
This route allows new users to register. Requires a JSON body with user information and a CSRF token.

### Login User (POST /api/users/login)
This route allows users to login. Requires a JSON body with user credentials and a CSRF token.

## Spots
### Get Spots (GET /api/spots)
This route retrieves a list of all spots.

### Create Spot (POST /api/spots)
This route allows users to create a new spot. Requires a JSON body with spot details and a CSRF token.

### Get Spots Owned by Current User (GET /api/spots/my-spots)
This route retrieves a list of spots owned by the currently authenticated user.

### Get Spot by ID (GET /api/spots/spot/:id)
This route retrieves details for a specific spot.

### Add Image to Spot ID (POST /api/spots/:id/images)
This route allows users to add an image to a specific spot. Requires a JSON body with image details and a CSRF token.

### Edit Spot by ID (POST /api/spots/:id)
This route allows users to edit a specific spot's details. Requires a JSON body with updated details and a CSRF token.

### Delete Spot by ID (DELETE /api/spots/:id)
This route allows users to delete a specific spot. Requires a CSRF token in the header.

### Get Reviews by Spot ID (GET /api/spots/:id/reviews)
This route fetches all reviews for a specific spot.

## Reviews
### Add Review by Spot ID (POST /api/spots/:id/reviews)
This route allows users to add a review for a specific spot. Requires a JSON body with review details and a CSRF token.

### Get All Reviews Current User (GET /api/reviews)
This route retrieves all reviews written by the currently authenticated user.

### Edit Existing Review by ID (PUT /api/reviews/:id)
This route allows users to edit their own review. Requires a JSON body with updated review details and a CSRF token.

### Delete Review by ID (DELETE /api/reviews/:id)
This route allows users to delete their own review. Requires a CSRF token in the header.

### Add Photo to Review by ID (POST /api/reviews/:id/images)
This route allows users to add a photo to a specific review. Requires a JSON body with image details and a CSRF token.

## Additional Routes to Bookings are defined but not used by this application currently.