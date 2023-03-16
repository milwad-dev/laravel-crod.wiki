- `PHP: ^8.0`
- `Laravel framework: ^9`
- `doctrine/dbal: ^3.6`

| Crod | L7                 | L8                 | L9                 | L10                |
|------|--------------------|--------------------|--------------------|--------------------|
| 1.0  | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x:                |
| 1.1  | :x:                | :x:                | :white_check_mark: | :white_check_mark: |
| 1.2  | :x:                | :x:                | :white_check_mark: | :white_check_mark: |

For installation, you can run this command in your terminal:

```shell
composer require milwad/laravel-crod
```

After, publish config files with this command:

```shell
php artisan vendor:publish --provider="Milwad\LaravelCrod\LaravelCrodServiceProvider" --tag="laravel-crod-config"
```

Now Laravel-crod successfully intalled.