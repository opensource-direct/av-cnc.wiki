## 1st: Download project dari Release v1.0

Berikut linknya: https://github.com/tinytrickz-official/avcnc/releases/tag/v1.0

![Screenshot 2024-12-31 at 14 57 18](https://github.com/user-attachments/assets/a29ba276-a87e-4f11-88f3-9be7cbb5d95f)

Ekstrak file .zip tersebut, kemudian buka dengan VSCode, kemudian buka terminal dan ikuti step-step dibawah ini

## 2nd: Setup

```sh
~$ composer install
```

![Screenshot 2024-12-31 at 05 40 54](https://github.com/user-attachments/assets/d89ad847-96ee-440d-a0de-4799b955ec53)

## 3rd: Create .gitignore

Create file `.gitignore`

![Screenshot 2024-12-31 at 05 43 15](https://github.com/user-attachments/assets/db5a98b6-2817-448b-8f4d-77fdd3ef0534)

Fill the file, with 

```.gitignore
/.phpunit.cache
/node_modules
/public/build
/public/hot
/public/storage
/storage/*.key
/storage/pail
/vendor
.env
.env.backup
.env.production
.phpactor.json
.phpunit.result.cache
Homestead.json
Homestead.yaml
auth.json
npm-debug.log
yarn-error.log
/.fleet
/.idea
/.nova
/.vscode
/.zed
```

## 4th: Install Spatie Laravel support HTML

```.sh
~$ composer require spatie/laravel-html
```

## 5th: Install UI

```.sh
~$ composer require laravel/ui
```

## 6th: Install Bootstrap Auth (template) - Bisa di SKIP tahap ini

```.sh
~$ php artisan ui bootstrap --auth
```

![Screenshot 2024-12-31 at 06 01 27](https://github.com/user-attachments/assets/5ebf8c64-7fa7-4375-a581-a0f12c3eba04)

## 7th: npm Install & Build

Lengkapi file berikut dari yang sebelum dan sesudah seperti berikut

Sebelum

![Screenshot 2024-12-31 at 14 53 50](https://github.com/user-attachments/assets/b3a5900c-bad9-4e1e-b62c-315bb72d8c38)

Sesudah

![Screenshot 2024-12-31 at 14 54 22](https://github.com/user-attachments/assets/b5062262-6438-495b-a421-92012c5190ba)


```.vite.config.js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: [
                'resources/css/app.css',
                'resources/js/app.js',
                'resources/sass/app.scss'
            ],
            refresh: true,
        }),
    ],
});

```

```.sh
~$ npm install
~$ npm run build
```

## 8th: Create .env File in Project

![Screenshot 2024-12-31 at 06 05 09](https://github.com/user-attachments/assets/9da2967d-4b92-480f-90b6-ab675ba26dcf)

Fill the file, with

```.env
APP_NAME=Laravel
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_TIMEZONE=UTC
APP_URL=http://localhost

APP_LOCALE=en
APP_FALLBACK_LOCALE=en
APP_FAKER_LOCALE=en_US

APP_MAINTENANCE_DRIVER=file
# APP_MAINTENANCE_STORE=database

PHP_CLI_SERVER_WORKERS=4

BCRYPT_ROUNDS=12

LOG_CHANNEL=stack
LOG_STACK=single
LOG_DEPRECATIONS_CHANNEL=null
LOG_LEVEL=debug

DB_CONNECTION=mysql <--- Server Database MySQL
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=db_evcnc2 <--- Nama Database (dibuat dulu di MySQL Server)
DB_USERNAME=root <--- Username MySQL Server
DB_PASSWORD=!!&21adi <--- Password MySQL Server

SESSION_DRIVER=database
SESSION_LIFETIME=120
SESSION_ENCRYPT=false
SESSION_PATH=/
SESSION_DOMAIN=null

BROADCAST_CONNECTION=log
FILESYSTEM_DISK=local
QUEUE_CONNECTION=database

CACHE_STORE=database
CACHE_PREFIX=

MEMCACHED_HOST=127.0.0.1

REDIS_CLIENT=phpredis
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

MAIL_MAILER=log
MAIL_HOST=127.0.0.1
MAIL_PORT=2525
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS="hello@example.com"
MAIL_FROM_NAME="${APP_NAME}"

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=
AWS_USE_PATH_STYLE_ENDPOINT=false

VITE_APP_NAME="${APP_NAME}"
```

Generate key with command `~$ php artisan key:generate`, kemudian jalankan command `~$ php artisan migrate`

![Screenshot 2024-12-31 at 14 16 26](https://github.com/user-attachments/assets/905f857f-60c5-47cd-aed8-3b438efa3f89)

Kemudian jalankan command `~$ php artisan serve`

https://github.com/user-attachments/assets/4ea253d9-8af9-41f6-b43f-6dd24ef8388a

Jika mengalami kendala seperti diatas kita hanya perlu menjalankan command `~$ npm run build`

![Screenshot 2024-12-31 at 14 20 05](https://github.com/user-attachments/assets/84d917b2-71d0-4301-b84a-0d5999e594a4)

Make sure tidak ada error dan cukup refresh kembali halaman terkait

https://github.com/user-attachments/assets/01f8c539-bb1b-4ee7-a6fe-a59809e0c5b9

Done.