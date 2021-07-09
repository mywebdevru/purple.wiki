yarn global add web-push 
web-push generate-vapid-keys 
Полученные ключи добавляем в .env 
php artisan passport:install 
php artisan websockets:serve 
