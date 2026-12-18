<p align="center"><img src="../assets/img/logo.svg" width="355" alt="Computatus Laravel Database"></p>

<p align="center">
    <img src="https://img.shields.io/badge/status-em%20desenvolvimento-orange.svg" alt="Status">
    <img src="https://img.shields.io/badge/PHP-%3E%3D%208.3-777BB4.svg" alt="PHP Version">
    <img src="https://img.shields.io/badge/Laravel-13.x-FF2D20.svg" alt="Laravel Version">
</p>

<p align="center">
    <a href="../README.md"><img src="https://flagcdn.com/40x30/us.png" width="28" height="21" alt="English"></a>&nbsp;&nbsp;<a href="README.pt-BR.md"><img src="https://flagcdn.com/40x30/br.png" width="28" height="21" alt="Português (Brasil)"></a>&nbsp;&nbsp;<a href="README.es-ES.md"><img src="https://flagcdn.com/40x30/es.png" width="28" height="21" alt="Español"></a>
</p>

## Sobre o Computatus Laravel Database

> **Nota:** Este repositório contém o pacote de banco de dados do Computatus SDK. Ele foi feito para ser instalado como dependência de aplicações Laravel, e não para ser usado como uma aplicação independente.

O **Computatus Laravel Database** é o pacote de banco de dados do Computatus SDK para aplicações Laravel. O objetivo é reunir, em um só lugar, as convenções, utilitários e extensões de banco de dados compartilhados pelos projetos Computatus, construídos sobre a camada de banco de dados do Laravel (Eloquent, query builder e migrations), para que cada projeto não precise reimplementá-los.

Este projeto é baseado no [Laravel Framework](https://laravel.com/) ([laravel/framework](https://github.com/laravel/framework)), mais especificamente no seu componente de banco de dados (`illuminate/database`), e parte dos seus conceitos e da sua forma de uso.

> ⚠️ **Projeto em fase inicial.** A API, a estrutura e os requisitos descritos abaixo ainda podem mudar.

## Aprendendo

A documentação de instalação, configuração e uso será adicionada conforme o pacote evoluir. Por enquanto, este README é a referência principal do projeto.

Como o pacote é construído sobre a camada de banco de dados do Laravel, a documentação oficial do Laravel é o melhor ponto de partida:

- [Database: Getting Started](https://laravel.com/docs/database)
- [Query Builder](https://laravel.com/docs/queries)
- [Migrations](https://laravel.com/docs/migrations)
- [Eloquent ORM](https://laravel.com/docs/eloquent)

Repositório: [computatus/sdk.laravel.database.php](https://github.com/computatus/sdk.laravel.database.php)

## Informações de versão

O pacote está sendo desenvolvido para o **Laravel 13** e exige **PHP 8.3 ou superior**, a versão mínima suportada pelo Laravel 13.

Versão | Illuminate | Status                            | Versão do PHP
:------|:-----------|:----------------------------------|:-------------
0.x    | 13.x       | Em desenvolvimento :construction: | >= 8.3

## Contribuindo

Contribuições do time são bem-vindas. Abra uma branch a partir da `master`, faça suas alterações e envie um merge/pull request para revisão.

## Créditos

- Time Computatus
- Baseado no [Laravel Framework](https://github.com/laravel/framework), de [Taylor Otwell](https://github.com/taylorotwell) e [seus contribuidores](https://github.com/laravel/framework/graphs/contributors)

## Código de conduta

Seja respeitoso e construtivo em issues, revisões e discussões. O [Código de Conduta](https://laravel.com/docs/contributions#code-of-conduct) do Laravel é uma boa referência do que se espera.

## Vulnerabilidades de segurança

Se você descobrir uma vulnerabilidade de segurança, não abra uma issue pública. Reporte diretamente ao time Computatus para que ela seja tratada com rapidez.

## Licença

O **Computatus Laravel Database** é software open source licenciado sob a [MIT LICENSE](../LICENSE.md), a mesma licença do Laravel Framework.
