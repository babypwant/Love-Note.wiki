* API ROUTES

   * This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

      * A logged-in user may view a list of all their notebooks as well as associated notes and can select them to view as well as use Navbar links to be redirected to create a new notebook or note for notebooks.

     - Homepage

        - `GET /api/notebooks/:id`
        - `DELETE /api//notebooks/:id`
        - `GET /api/notes/:id`
        - `DELETE /api/notes/:id`

     - Notebooks
      -A logged-in user can create, edit or delete notebooks & view/delete notes from here as well as choose a theme for the notebook cover that they've created.
        - `GET /api/notebooks/:id`
        - `POST/api/notebooks/:id`
        - `PUT/api/notebooks/:id`
        - `DELETE /api//notebooks/:id`
        - `GET /api/notes/:id`
        - `DELETE /api/notes/:id`

     - Notes
      -A logged-in user can create notes here as well as save the work they've done on the notes or delete them if they choose.
        - `GET /api/notes/:id`
        - `POST/api/notes/:id`
        - `PUT /api/notes/:id`
        - `PATCH/api/notes/:id`
        - `DELETE /api/notes/:id`

     - Reminder
      -A logged-in user can create reminders for themselves to take notes for later, Ideally, you would click a button and delete the set reminder.
        - `GET /api/reminders/:id`
        - `POST/api/notebooks/:id`
        - `PUT /api/notes/:id`
        - `PATCH/api/notes/:id`
        - `DELETE /api//notebooks/:id`

