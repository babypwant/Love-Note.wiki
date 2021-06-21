* API ROUTES
   * This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
      * A logged-in user may view a list of all their notebooks and can select them to view as well as use Navbar links to be redirected to create a new Notebook or note 
        - `POST /api/lists/:id`
        - `DELETE /api//lists/:id`
        - `POST /api/tasks/:id`
        - `DELETE /api/tasks/:id`