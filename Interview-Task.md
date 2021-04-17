# Welcome to the Think Engineer Interview Task.

## What already exists?

We have created this basic App using feathersJS for the API, and Vuetify for the front end. The backend is very simple and is a default Feathers application with local authentication strategy, which uses the users service. A user can have an email address and a password. When the user logs in they are issues a JWT. For data storage Nedb is used, which creates a local file which acts as a database.

From within the /server folder you can run the Feathers application with `npm run dev`. This will run it with nodemon so your changes take immediate effect.

This will expose and API on http://localhost:3030

Two endpoints are available, /users and /authentication.

/users is used to find, get, create, update, patch and remove users.

/authenticate is used to sign in with existing user credentials, and get a JWT.

The Vuetify application uses FeathersVuex to integrate with the backend. There are 3 views currently; login, register and dashboard, as pictured below.

![Login page](https://drive.google.com/uc?id=1n_SAQv0Z624ptVhRIsiRE9GQTnG0tyvI)

The login page requires your email address and password to be provided, and if they are correct you will be resirected to the dashboard.

![Register page](https://drive.google.com/uc?id=1BhHKL5pWYWaXxtzPlzTg4SvkyBC05Gij)

If you do not yet have an account you can signup with one on the register page.

![Dashboard](https://drive.google.com/uc?id=15AEXpa2ivcqRSeSrTwOBiaWy2To2gAn3)

The dashboard is only accessible if you are logged in with valid credentials. This page has a logout button.

You can run the frontend from within the client folder, using `npm run serve`.

It is then accessible at http://localhost:8080

## Your Tasks

There are a number of tasks that I want you to complete during the interview, however you are welcome to try and do them beforehand for practise, but I will still want you to do them live during the interview.

### Task 1 - Sensors Service

Use the Feathers CLI to generate a new service called 'sensors'. This should require authentication to be used.

To create a device, the following information is required:
* Name - name should be unique
* Location - this should store latitude and longitude
* status - This can be set to one of two values; 'active' or 'inactive'

When created, the user creating the sensor should be set as teh owner of the device using the Feathers hook, [associateCurrentUser](https://teddy-error.gitbooks.io/feathersjs/content/api/authentication/hooks.html#associatecurrentuser).

Write unit tests to prove ensure that when the following 





