# Task List (Laravel Application)

**Task List** is a basic task web application where users can create, store, mark as complete/incomplete and delete the tasks.

## Prerequisites

- Docker

## Usage

01. Build and run the containers.

``` bash
docker-compose up -d
```

02. Run database migrations.

``` bash
docker-compose exec app php artisan migrate
```
