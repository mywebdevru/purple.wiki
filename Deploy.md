## Web Push and Websockets
yarn global add web-push <br/>
web-push generate-vapid-keys <br/>
Полученные ключи добавляем в .env <br/>
php artisan passport:install <br/>
php artisan websockets:serve <br/>

## Search

в .env добавить SCOUT_DRIVER=tntsearch <br/>
после установки модулей, сборки и засеивания необходимо выполнить <br/>
php artisan scout:import "App\Models\User" <br/>
проверить состояние импорта можно php artisan scout:status (если это надо) <br/>
в storage появится файл users.index (права на него должны быть у www-data) <br/>