## Required installations
###### This project is being created in Laravel 10.*
* PHP
* Composer
* npm
* node
###### For the time being, the project uses MySql as it's database, it may change in the future, check the wiki for further notice

### Composer in linux notes:
##### In case there is an error on composer install, use the following commands:
`sudo apt-get install php-mbstring`

`sudo apt-get install php-xml`

## Clonning this repository
1. Run `git clone <url>`
2. Run `composer install`
3. Run `npm install`
4. Run `mv .env.example .env`
5. Run `php artisan key:generate`
6. Run `php artisan migrate`
7. Run `npm run build`
8. Run `php artisan serve`
9. Run `npm run dev`
10. Go to link localhost:8000
