## Instrucciones

**Crear la base de datos y modificar el archivo .env.example**
- CREATE DATABASE IF NOT EXISTS agenda;
- Renombrar el archivo como `.env` y colocar los datos correspondientes.


**Ejecuar los siguientes comandos dentro del proyecto**
- `composer install`
- `php artisan key:generate`
- `php artisan config:cache`
- `php artisan migrate`