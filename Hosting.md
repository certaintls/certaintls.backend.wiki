## Dev and Staging
Put below containers in a shared network, e.g. certaintls

1. Database: [mariadb](https://hub.docker.com/_/mariadb)  `docker run --name mariadb -e MYSQL_ROOT_PASSWORD=XXXXXXXXX -d mariadb`
1. Application: [drupal](https://hub.docker.com/_/drupal) `docker run --name certaintls.app -p 80:80 -d drupal:8`
1. Caching: [redis](https://hub.docker.com/_/redis) `docker run --name redis -d redis`
1. Web server/proxy: [caddy](https://hub.docker.com/_/caddy) `
docker run --name caddy -p 443:443 -d caddy caddy reverse-proxy --from localhost --to certaintls.app:80`
