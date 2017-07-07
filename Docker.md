## Postgres

```bash
docker run --name postgres -p 5432:5432 -e POSTGRES_PASSWORD= -e POSTGRES_USER=root -d postgres:9.5
```

## Mysql
```bash
docker run --name mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD= -e MYSQL_ALLOW_EMPTY_PASSWORD=1 -d mysql:5.6
```

## redis
```bash
docker run --name redis -p 6379:6379 -d redis:3.0
```

## memcached
```bash
docker run --name memcached -p 11211:11211 -d memcached:1.4
```

#### Mysql configuration
```bash
cp ~/Code/Dashboard/scripts/db/my.cnf.sample ~/.my.cnf
```

