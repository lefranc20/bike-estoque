# Bike Estoque

Sistema de controle de estoque para uma revendedora de peças de bicicleta: cadastro de produtos e categorias, controle de quantidade e registro de entradas, saídas e ajustes de estoque, com dashboard de indicadores, gráfico de movimentações por período, exportação de relatórios em CSV/PDF e controle de acesso por papéis (admin/padrão).

**Demo online:** [bike-estoque.vercel.app](https://bike-estoque.vercel.app/)

![GIF de demonstração](https://github.com/user-attachments/assets/78e4c381-2d25-480a-89d8-63ef82eedf58)

## Tecnologias Utilizadas

[![PHP 8.4.1+](https://img.shields.io/badge/PHP-8.4.1%2B-777BB4?logo=php&logoColor=white)](https://www.php.net/) [![Laravel 13](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)](https://laravel.com/) [![Laravel Sanctum](https://img.shields.io/badge/Sanctum-FF2D20?logo=laravel&logoColor=white)](https://laravel.com/docs/sanctum) [![Vue 3](https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white)](https://vuejs.org/) [![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)](https://vite.dev/) [![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/) [![SQLite (local)](https://img.shields.io/badge/SQLite-local-07405E?logo=sqlite&logoColor=white)](https://www.sqlite.org/) [![PostgreSQL (produção)](https://img.shields.io/badge/PostgreSQL-produ%C3%A7%C3%A3o-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/) [![CI](https://github.com/lefranc20/bike-estoque/actions/workflows/ci.yml/badge.svg)](https://github.com/lefranc20/bike-estoque/actions/workflows/ci.yml)

- **Frontend** — Vue 3, Vue Router, Pinia, Vite e Tailwind CSS.
- **Backend** — PHP, Laravel 13, Sanctum e Dompdf.
- **Banco de dados** — SQLite no desenvolvimento e PostgreSQL em produção.
- **Testes e CI** — PHPUnit, Vitest e GitHub Actions.

## Como rodar localmente

PHP 8.4.1+, SQLite, Composer e Node.js 22.18+ (série 22) ou 24.12+.

### Backend

```powershell
cd backend
composer install
Copy-Item .env.example .env
php artisan key:generate
if (!(Test-Path database/database.sqlite)) { New-Item database/database.sqlite }
```

Preencha `ADMIN_USERNAME` e `ADMIN_PASSWORD` no `backend/.env`.

```powershell
php artisan migrate --seed
php artisan serve --host=localhost
```

### Frontend

Em outro terminal, na raiz do projeto:

```powershell
cd frontend
npm ci
Copy-Item .env.example .env
npm run dev
```
