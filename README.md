<p align="center"><img src="assets/img/logo.svg" width="355" alt="Computatus Laravel Database"></p>

<p align="center">
    <img src="https://img.shields.io/badge/status-in%20development-orange.svg" alt="Status">
    <img src="https://img.shields.io/badge/PHP-%3E%3D%208.3-777BB4.svg" alt="PHP Version">
    <img src="https://img.shields.io/badge/Laravel-13.x-FF2D20.svg" alt="Laravel Version">
</p>

<p align="center">
    <a href="README.md"><img src="https://flagcdn.com/40x30/us.png" width="28" height="21" alt="English"></a>&nbsp;&nbsp;<a href="docs/README.pt-BR.md"><img src="https://flagcdn.com/40x30/br.png" width="28" height="21" alt="Português (Brasil)"></a>&nbsp;&nbsp;<a href="docs/README.es-ES.md"><img src="https://flagcdn.com/40x30/es.png" width="28" height="21" alt="Español"></a>
</p>

## About Computatus Laravel Database

> **Note:** This repository contains the database package of the Computatus SDK. It is meant to be installed as a dependency of Laravel applications, not used as a standalone application.

**Computatus Laravel Database** is the database package of the Computatus SDK for Laravel applications. Its goal is to gather, in one place, the database conventions, utilities and extensions shared by Computatus projects, built on top of Laravel's database layer (Eloquent, the query builder and schema migrations), so each project does not have to reimplement them.

This project is based on the [Laravel Framework](https://laravel.com/) ([laravel/framework](https://github.com/laravel/framework)), more specifically on its database component (`illuminate/database`), and builds on its concepts and usage.

> ⚠️ **Early stage project.** The API, structure and requirements described below may still change.

## Learning

Installation, configuration and usage documentation will be added as the package evolves. For now, this README is the main reference for the project.

Since the package builds on Laravel's database layer, the official Laravel documentation is the best starting point:

- [Database: Getting Started](https://laravel.com/docs/database)
- [Query Builder](https://laravel.com/docs/queries)
- [Migrations](https://laravel.com/docs/migrations)
- [Eloquent ORM](https://laravel.com/docs/eloquent)

Repository: [computatus/sdk.laravel.database.php](https://github.com/computatus/sdk.laravel.database.php)

## Version Information

The package is being built for **Laravel 13** and requires **PHP 8.3 or higher**, the minimum version supported by Laravel 13.

Version | Illuminate | Status                        | PHP Version
:-------|:-----------|:------------------------------|:-----------
0.x     | 13.x       | In development :construction: | >= 8.3

## Contributing

Contributions from the team are welcome. Create a branch from `master`, make your changes and open a merge/pull request for review.

## Credits

- Computatus Team
- Based on the [Laravel Framework](https://github.com/laravel/framework), by [Taylor Otwell](https://github.com/taylorotwell) and [its contributors](https://github.com/laravel/framework/graphs/contributors)

## Code of Conduct

Be respectful and constructive in issues, reviews and discussions. Laravel's [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct) is a good reference for what is expected.

## Security Vulnerabilities

If you discover a security vulnerability, please do not open a public issue. Report it directly to the Computatus team so it can be addressed promptly.

## License

**Computatus Laravel Database** is open source software licensed under the [MIT LICENSE](LICENSE.md), the same license as the Laravel Framework.
