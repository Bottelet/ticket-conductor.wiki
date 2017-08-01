To set-up the frontend you will need to install webpack dev server globally

`npm install webpack-dev-server -g`
than cd into the frontend project and do a `npm install`
while we wait you wanna change the config in `config/config.js` and change the `client_secret` to the number 2 key you got from the `passport:install` command in "Setting up the backend" if you have used anything else than `php artisan serve` for the backend, the url might not be correct, than you also have to change the api_url and app_url.

Done