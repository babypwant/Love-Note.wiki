* API ROUTES

   * This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

      * A logged-in user may view a list of all their notebooks as well as associated notes and can select them to view as well as use Navbar links to be redirected to create a new notebook or note for notebooks

       - HOME

        - `GET /api/notebooks/:id`
        - `DELETE /api//notebooks/:id`
        - `GET /api/notes/:id`
        - `DELETE /api/notes/:id`

