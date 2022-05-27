# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## TRACKS === SPOTS Equivalent

  * A logged in user(host/owner) may delete one of their own track, removing it from the list of visible tasks without causing a refresh/redirect.
    
    * `DELETE /api/tracks/:id`
    * `POST /api/tracks/`
    * `PUT /api/tracks/:id`
    * `GET /api/tracks gets all tracks`
    * `GET /api/tracks/:id get one track`
    

## Reviews

  * A logged in user may delete one of their own Reviews, removing it from the list of visible track reviews without causing a refresh/redirect.

    * `DELETE /api/tracks/:id/reviews/:id`
    * `POST /api/tracks/:id/reviews`
    * `PUT /api/tracks/:id/reviews/:id`
    * `GET /api/tracks/:id/reviews` all reviews for a track 

