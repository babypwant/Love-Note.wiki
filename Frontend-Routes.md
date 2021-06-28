- User-facing routes

  - /login

    - Log in page (This page displays a log in form)
      - `GET /login`
      - `POST /login`

  - /signup

    - This page displays a signup form.
      - `GET /signup`
      - `POST /signup`

  - /

    - This will show a splash screen and give the user an option of logging in, signing up, or trying a demo user first.
      - `GET /`

  - /notes

    - This page displays a form with which a logged-in user can craft a new note, as well as a navigation bar and a logout button.
      - `GET /notes`
      - `POST /notes`

  - /notes/:id

    - This page displays a specific note where you can edit its name or title as well as delete it.
      - `GET /notes/:id`
      - `PUT/PATCH /notes/:id`
      - `DELETE /notes/:id`

  - /notebooks

    - This page displays a form with which a logged-in user can craft a new list, as well as a navigation bar with login/signup or logout buttons.
      - `GET /notebooks`
      - `POST /notebooks`

  - /notebooks/:id
    - This page displays individual books, as well as a navigation bar with a logout button. If the logged-in user owns the book, this page also displays an update and delete button. The logged-in owners of those books can update or delete them.
      - `GET /notebooks/:id`
      - `PUT/PATCH /notebooks/:id`
      - `DELETE /notebooks/:id`
