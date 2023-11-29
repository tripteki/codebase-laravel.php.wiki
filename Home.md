# Laravel.php Codebase

***

### Installation

`git clone https://github.com/tripteki/codebase-laravel.php.git` `{codebase}` `/` `&& cd` `{codebase}` `/`
<br />
`curl -L https://raw.githubusercontent.com/tripteki/laravel.php/main/.env.example -o .env`
<br />

***

### Configuration

***(Optional)***

**Feature/Module**

`git merge` `origin/feature_module/` `{branch}`

***(Mandatory)***

`rmdir .git/ && git init && git add .`
<br />
`composer install && composer require laravel/sanctum && npm install`
<br />
`php artisan key:generate`
<br />
`php artisan cache:clear && php artisan migrate:fresh`
<br />

***

### Features/Modules

**Auth**

* `origin/feature_module/auth`<br />`php artisan jwt:secret`
* `php artisan breeze:install blade`
* `php artisan breeze:install vue --inertia --ssr` `--typescript`<br />`\App\Http\Middleware\HandleInertiaRequests::class` to the most bottom `web`
* `php artisan breeze:install react --inertia --ssr` `--typescript`<br />`\App\Http\Middleware\HandleInertiaRequests::class` to the most bottom `web`

**Monitor**

[Here...](https://laravel-news.com/laravel-pulse)

***

### Development

`php artisan make:model` `{scope}` `--migration --requests --resource --controller (--api) --test`
<br />
`php artisan module:make` `{scope}`

**Build**<br />
`./bin/project -b`

### Run

**Lint**<br />
`./bin/project -l`

**Test**<br />
`./bin/project -t`

**Serve**<br />
`php artisan octane:start --host=localhost`
<br />
`npm run build`
