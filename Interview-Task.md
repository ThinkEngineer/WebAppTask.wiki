# Welcome to the Think Engineer Interview Task.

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





