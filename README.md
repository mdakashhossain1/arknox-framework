# Arknox Framework

The core package of [Arknox](https://mdakashhossain1.github.io/Arknox-Framwork/): the Laravel 12.75 core (MIT) plus a built-in turbo server, a PHP to machine-code compiler, AI SEO, security headers and PHP upgrade tooling.

Start a new application with the skeleton:

```bash
composer create-project arknox/arknox my-app
```

## What this package adds to the Laravel core

| Feature | Command / entry point | Measured result |
| :--- | :--- | :--- |
| Native server (routes compiled to Rust, VPS) | `php arknox build:server`, `php arknox serve --native` | 3.9x to 4.8x Laravel Rust with database sessions; 1.17x to 3.6x with cookie sessions |
| Turbo persistent server | `php arknox serve --turbo` | 4.1x to 5.6x the throughput of Laravel 12 with database sessions |
| Native compiler (strict PHP to x86-64) | `php arknox build:native file.php [--dll]` | 12x to 34x faster than PHP; 2.7 MB RAM vs 21 to 27 MB |
| Traditional & AI SEO | `seo()`, `seo_meta()`, `/robots.txt`, `/sitemap.xml`, `/llms.txt` | |
| Security headers | `config/security.php` | |
| PHP 8.2 to 8.5 upgrade checks and fixes | `php arknox upgrade:check`, `upgrade:fix` | |
| Laravel package compatibility | automatic `Illuminate\*` to `Arknox\*` aliasing | Tested with Sanctum and Spatie Permission |

On PHP-FPM or `php -S` the request path is the same as Laravel's, so the speed is the same; the gains come from turbo and the compiler. Full numbers: [benchmark report](https://github.com/mdakashhossain1/arknox-app/blob/main/BENCHMARK_REPORT.md).

## Links

- Website: <https://mdakashhossain1.github.io/Arknox-Framwork/>
- Application skeleton: [`arknox/arknox`](https://github.com/mdakashhossain1/arknox-app)
- Development repository: [Arknox-Framwork](https://github.com/mdakashhossain1/Arknox-Framwork)

## License

MIT. Includes the Laravel framework, copyright Taylor Otwell, also MIT. Laravel is a trademark of Taylor Otwell; Arknox is not affiliated with Laravel.
