<p align="center"><img src="../assets/img/logo.svg" width="355" alt="Computatus Laravel Database"></p>

<p align="center">
    <img src="https://img.shields.io/badge/estado-en%20desarrollo-orange.svg" alt="Status">
    <img src="https://img.shields.io/badge/PHP-%3E%3D%208.3-777BB4.svg" alt="PHP Version">
    <img src="https://img.shields.io/badge/Laravel-13.x-FF2D20.svg" alt="Laravel Version">
</p>

<p align="center">
    <a href="../README.md"><img src="https://flagcdn.com/40x30/us.png" width="28" height="21" alt="English"></a>&nbsp;&nbsp;<a href="README.pt-BR.md"><img src="https://flagcdn.com/40x30/br.png" width="28" height="21" alt="Português (Brasil)"></a>&nbsp;&nbsp;<a href="README.es-ES.md"><img src="https://flagcdn.com/40x30/es.png" width="28" height="21" alt="Español"></a>
</p>

## Acerca de Computatus Laravel Database

> **Nota:** Este repositorio contiene el paquete de base de datos del Computatus SDK. Está pensado para instalarse como dependencia de aplicaciones Laravel, no para usarse como una aplicación independiente.

**Computatus Laravel Database** es el paquete de base de datos del Computatus SDK para aplicaciones Laravel. Su objetivo es reunir, en un solo lugar, las convenciones, utilidades y extensiones de base de datos compartidas por los proyectos Computatus, construidas sobre la capa de base de datos de Laravel (Eloquent, el query builder y las migraciones), para que cada proyecto no tenga que reimplementarlas.

Este proyecto está basado en el [Laravel Framework](https://laravel.com/) ([laravel/framework](https://github.com/laravel/framework)), más específicamente en su componente de base de datos (`illuminate/database`), y parte de sus conceptos y de su forma de uso.

> ⚠️ **Proyecto en fase inicial.** La API, la estructura y los requisitos descritos a continuación aún pueden cambiar.

## Aprendizaje

La documentación de instalación, configuración y uso se agregará a medida que el paquete evolucione. Por ahora, este README es la referencia principal del proyecto.

Como el paquete se construye sobre la capa de base de datos de Laravel, la documentación oficial de Laravel es el mejor punto de partida:

- [Database: Getting Started](https://laravel.com/docs/database)
- [Query Builder](https://laravel.com/docs/queries)
- [Migrations](https://laravel.com/docs/migrations)
- [Eloquent ORM](https://laravel.com/docs/eloquent)

Repositorio: [computatus/sdk.laravel.database.php](https://github.com/computatus/sdk.laravel.database.php)

## Información de versiones

El paquete se está desarrollando para **Laravel 13** y requiere **PHP 8.3 o superior**, la versión mínima soportada por Laravel 13.

Versión | Illuminate | Estado                       | Versión de PHP
:-------|:-----------|:-----------------------------|:--------------
0.x     | 13.x       | En desarrollo :construction: | >= 8.3

## Contribuir

Las contribuciones del equipo son bienvenidas. Crea una rama a partir de `master`, realiza tus cambios y abre un merge/pull request para revisión.

## Créditos

- Equipo Computatus
- Basado en el [Laravel Framework](https://github.com/laravel/framework), de [Taylor Otwell](https://github.com/taylorotwell) y [sus contribuidores](https://github.com/laravel/framework/graphs/contributors)

## Código de conducta

Sé respetuoso y constructivo en issues, revisiones y discusiones. El [Código de Conducta](https://laravel.com/docs/contributions#code-of-conduct) de Laravel es una buena referencia de lo que se espera.

## Vulnerabilidades de seguridad

Si descubres una vulnerabilidad de seguridad, no abras un issue público. Repórtala directamente al equipo Computatus para que pueda atenderse con rapidez.

## Licencia

**Computatus Laravel Database** es software open source licenciado bajo la [MIT LICENSE](../LICENSE.md), la misma licencia del Laravel Framework.
