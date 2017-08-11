To set-up the frontend you will need to install webpack dev server globally

`npm install webpack-dev-server -g` (Might have to do it with sudo)

cd into the frontend project and do an `npm install`

while we wait you wanna change the config in `config/config.js` and change the `client_secret` to the number 2 key you got from the `passport:install` command in "Setting up the backend" if you have used anything else than
`php artisan serve` for the backend, the URL might not be correct then you also have to change the api_url and app_url.

and then `webpack-dev-server --inline --hot` which will make the frontend accessible on localhost:8080·

Done