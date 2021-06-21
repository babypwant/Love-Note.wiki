- Users

  - Sign Up

  - As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

    - When I'm on the /signup page:
    - I would like to be able to enter a username, email, and password on a clearly laid out page.
    - I would like the website to log me in upon successful completion of the sign-up form.
    - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - I would like the website to provide me information about validation errors.
    - So that I can try again with new inputs.

  - Log in

  - As a registered and unauthorized user, I want to be able to log in to the website via a log-in form

    - /login page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
      - So that I can seamlessly access the site's functionality
    - with invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill the forms I entered valid data into.

  - Demo User

  - As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.

    - When I'm on either the /signup or /login pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
    - So that I can test the site's features and functionality without needing to stop and enter credentials.

  - Log out
  - As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    - While on any page of the site:
    - I can log out of my account and be redirected to a page displaying recent tasks and lists.
      - So that I can easily log out to keep my information secure.

---

- FauxTasks

  - Create Tasks

  - As a logged in user, I want to be able to post new tasks.

    - When I'm on the /new-task page:
    - I can write and submit a new task.
      - So that I can organize my tasks and lists.

  - Displaying Tasks

  - As a logged in or logged out user, I want to be able to view a selection of the most recent tasks (graphs, bullet points, and detailed description of tasks).

    - When I'm on the /tasks page:
    - I can view the ten most recently posted tasks.
      - So that I can create and assign tasks.

  - Updating Tasks

  - As a logged in user, I want to be able to edit my tasks by clicking an Edit button associated tasks appear.

    - When I'm on the /tasks, /tasks/:id, or /users/:id/tasks pages:
    - I can click "Edit" to make permanent changes to tasks I have created.
      - So that I can fix any errors I make in my tasks.

  - Deleting Tasks

  - As a logged in user, I want to be able to delete my tasks by clicking a Delete button associated with the tasks anywhere that tasks appear.
    - When I'm on the /tasks, /tasks/:id, or /users/:id/tasks pages:
    - I can click "Delete" to permanently delete tasks I have created.

- FauxLists

  - Create Lists

  - As a logged in user, I want to be able to post new lists.

    - When I'm on the /new-list page:
    - I can write and submit a new lsit.
      - So that I can organize my lists.

  - Displaying Lists

  - As a logged in or logged out user, I want to be able to view a selection of the most recent lists.

    - When I'm on the /lists page:
    - I can view the ten most recently posted lists.
      - So that I can create and new lists.

  - Updating Lists

  - As a logged in user, I want to be able to edit my lists by clicking an Edit button associated with the lists.

    - When I'm on the /lists, /lists/:id, or /users/:id/lists pages:
    - I can click "Edit" to make permanent changes to lists I have created.
      - So that I can fix any errors I make in my lists.

  - Deleting List

  - As a logged in user, I want to be able to delete my lists by clicking a Delete button associated with the tasks anywhere that tasks appear.
    - When I'm on the /lists, /lists/:id, or /users/:id/lists pages:
    - I can click "Delete" to permanently delete lists I have created.
  - As a logged in user, if I delete an incomplete list, I want to be informed.

  - List Summary

  - As a logged in user, I want to be able to view a detailed summary of the number of tasks on a list.

    - When I'm on the /lists/:id/summary pages:
    - I want to be able to view a summary including the remaining amount of time for all incomplete tasks.
    - I want to be able to view a percentage of list completion.

  - Search

  - As a logged in user, I want to type in a keyword and able to see relevant tasks.

    - When I'm on the /, /lists/:id pages:
    - I want to be able to view the remaining amount of time for my searched tasks.
    - I want to be able to filter my result
      - by date
      - by name
      - by priority
      - by list
      - by user
      - by multiple filters

  - Demo Button

    - As a demo user, I want to have full access to the functionalities to demo test.
      - When I'm on the appropriate route:
        - I want to be able to:
          - create tasks
          - create lists
          - delete tasks and lists
          - search through my lists
          - filter the search results
          - see a summary of my lists
