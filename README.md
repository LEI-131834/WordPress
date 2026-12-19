# WordPress com Docker Compose

Aplicação multi-contentor (Ficha Laboratorial 6, tarefa C – Engenharia de Software, Iscte): site WordPress com o meu CV, base de dados MySQL e administração via phpMyAdmin.

## Estrutura

```
WordPress/
|-- docker-compose.yml   <- 3 contentores (wordpress, mysql, phpmyadmin) e rede wp_net
|-- .env                 <- passwords usadas no docker-compose.yml
|-- db/
|   `-- backup.sql       <- mysqldump da base de dados "wordpress"
|-- wp-content/          <- temas, plugins e uploads
`-- README.md
```

## Serviços e acessos

| Serviço | URL | Utilizador | Password |
| :-- | :-- | :-- | :-- |
| WordPress (site) | http://localhost | – | – |
| WordPress (wp-admin) | http://localhost/wp-admin/ | `admin` | `Admin_2026!wp` |
| phpMyAdmin | http://localhost:8081 | `root` | `RootPass_2026!` |
| MySQL (interno, rede `wp_net`) | `db:3306` | `wpuser` | `WpUserPass_2026!` |

- **Porta do WordPress:** 80
- **Porta do phpMyAdmin:** 8081
- **Utilizador do wp-admin:** `admin`
- **Password do wp-admin:** `Admin_2026!wp`

> Credenciais exclusivamente para este exercício académico, num ambiente local.

## Arrancar a aplicação

```bash
docker compose up -d
```

Em seguida, restaurar o conteúdo guardado neste repositório:

```bash
# base de dados
docker exec -i wp_mysql mysql -uroot -p'RootPass_2026!' wordpress < db/backup.sql

# temas, plugins e uploads
docker cp ./wp-content/. wp_wordpress:/var/www/html/wp-content/
docker exec wp_wordpress chown -R www-data:www-data /var/www/html/wp-content
```

O site (página "Curriculum Vitae") fica disponível em http://localhost.

## Como foram gerados os ficheiros guardados

```bash
# dump da base de dados
docker exec wp_mysql mysqldump -uroot -p'RootPass_2026!' --single-transaction --set-gtid-purged=OFF wordpress > db/backup.sql

# wp-content
docker cp wp_wordpress:/var/www/html/wp-content ./wp-content
```

## Parar a aplicação

```bash
docker compose down        # mantém os volumes
docker compose down -v     # remove também os volumes (apaga a base de dados)
```
