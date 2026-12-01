# Laravel + Docker + MySQL + Redis

![PHP](https://img.shields.io/badge/PHP-8.1--FPM-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-10-FF2D20?logo=laravel&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-1.21-009639?logo=nginx&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

*Boilerplate* de infraestrutura para **começar um projeto Laravel do zero** com **Docker Compose**, sem precisar instalar PHP, Composer, MySQL ou Redis na máquina. O ambiente usa a arquitetura típica de produção para aplicações PHP: **Nginx** na frente do **PHP-FPM**, banco **MySQL** e **Redis** para cache, sessões e filas.

## O que o projeto demonstra

- **Imagem PHP 8.1-FPM customizada** com Composer e as extensões `pdo_mysql`, `mbstring`, `gd`, `zip`, `exif` e `redis` (compilada a partir do PECL).
- **Execução com usuário não-root** (`laraveluser`, UID 1000) dentro do container, por segurança e para evitar problemas de permissão nos volumes.
- **Nginx** configurado como servidor web e proxy FastCGI para o PHP-FPM.
- **MySQL 8.0** com volume nomeado para persistir os dados e *general log* habilitado para depuração das queries.
- **Redis** com limite de memória e política de descarte `allkeys-lru`, como um cache de verdade.
- **Rede bridge interna** isolando a comunicação entre os serviços.

## Arquitetura

```
                ┌──────────────────────── rede "internal" ────────────────────────┐
 Navegador :80 ─┼─► nginx ──(FastCGI :9000)──► php (8.1-FPM) ──► mysql (8.0) :3306 │
                │                                    └─────────► redis :6379      │
                └─────────────────────────────────────────────────────────────────┘
```

## Estrutura

```
.
├── docker-compose.yml
├── docker
│   ├── mysql/my.cnf        # Configuração do MySQL
│   ├── nginx/              # Dockerfile e default.conf
│   ├── php/                # Dockerfile e local.ini (uploads de 40 MB)
│   └── redis/              # Dockerfile e redis.conf
└── sample/                 # Seu projeto Laravel (criado no passo 2)
```

## Como executar

### Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/) e Docker Compose

### 1. Clonar o repositório

```bash
git clone https://github.com/JoaoLucasXavier/laravel-docker-mysql-and-redis.git
cd laravel-docker-mysql-and-redis
```

### 2. Criar o projeto Laravel na pasta `sample`

O próprio container PHP cria o projeto, usando o Composer e a mesma versão de PHP do ambiente:

```bash
mkdir sample
docker compose build
docker compose run --rm php composer create-project "laravel/laravel:^10.0" .
```

### 3. Configurar o `.env`

Edite o arquivo `sample/.env` para apontar para os containers:

```dotenv
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=user
DB_PASSWORD=password

CACHE_DRIVER=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis

REDIS_HOST=redis
REDIS_PASSWORD=null
REDIS_PORT=6379
```

### 4. Subir os containers

```bash
docker compose up -d
```

### 5. Preparar a aplicação

```bash
docker compose exec php php artisan key:generate
docker compose exec php php artisan config:cache
docker compose exec php php artisan migrate
```

### 6. Acessar

| Recurso   | URL / Acesso                                             |
| --------- | -------------------------------------------------------- |
| Aplicação | http://localhost                                         |
| MySQL     | `localhost:3306` (`user` / `password` ou `root` / `root`) |
| Redis     | `localhost:6379`                                         |

## Comandos úteis

```bash
docker compose exec php bash                    # Terminal no container PHP
docker compose exec php php artisan tinker      # Tinker
docker compose exec mysql mysql -u root -p      # Cliente MySQL
docker compose exec redis redis-cli             # Cliente Redis
docker compose logs -f nginx                    # Logs do Nginx
docker compose down                             # Para os containers
```

### (Opcional) Criar outro usuário no MySQL

```sql
CREATE USER 'new_user'@'%' IDENTIFIED BY 'your_user_password';
GRANT ALL ON laravel.* TO 'new_user'@'%';
FLUSH PRIVILEGES;
```

> O container PHP roda com UID `1000`. Se o seu usuário no host tiver outro UID e aparecerem erros de permissão em `sample/`, ajuste o UID no [Dockerfile do PHP](docker/php/Dockerfile).

## Tecnologias

- Docker / Docker Compose
- PHP 8.1-FPM / Composer
- Laravel
- Nginx
- MySQL 8.0
- Redis

## Autor

**João Lucas Xavier Gonçalves**, Desenvolvedor Full Stack

[LinkedIn](https://www.linkedin.com/in/joaolucasxaviergoncalves/) · [GitHub](https://github.com/JoaoLucasXavier)

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
