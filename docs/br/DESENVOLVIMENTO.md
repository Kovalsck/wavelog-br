# wavelog-br — Ambiente de desenvolvimento

## Requisitos

- Docker Engine 24+ com o plugin `docker compose`.
- Usuário do host com UID/GID 1000 (padrão no Ubuntu). Se for outro, exporte
  `PUID` e `PGID` antes de subir (veja abaixo).

## Subir o ambiente

```bash
docker compose -f docker-compose.dev.yml up -d --build
```

Abra http://localhost:8086 e siga o instalador:

| Campo | Valor |
|---|---|
| Hostname or IP | `wavelog-db` |
| Database name | `wavelog` |
| Username | `wavelog` |
| Password | `wavelog` |

O instalador grava `application/config/docker/config.php` e `database.php` no
seu diretório de trabalho. Esses arquivos estão no `.gitignore`.

## Como funciona

- A imagem é construída a partir do `Dockerfile` do upstream (PHP 8.5 + Apache),
  sem alterações.
- O diretório do repositório é montado em `/var/www/html`, então mudanças em
  PHP, views, JS e CSS aparecem sem rebuild. Só é preciso `--build` de novo se
  o `Dockerfile` mudar.
- `DOCKER_DEVELOPMENT=true` mostra os erros PHP na tela.
- `PUID`/`PGID` fazem o Apache rodar com o seu usuário, então o app consegue
  escrever em `uploads/`, `application/cache/` etc. e os arquivos criados ficam
  com o seu dono.
- Como o código é montado do host, as URLs incluem `index.php`
  (o `Dockerfile` só remove isso dentro da imagem).
- O banco fica no volume `wavelog-br-dbdata` (MariaDB 11.4).

## Variáveis opcionais

Podem ir num arquivo `.env` na raiz (já está no `.gitignore`):

```
PUID=1000
PGID=1000
WAVELOG_PORT=8086
ADMINER_PORT=8087
WAVELOG_DB_NAME=wavelog
WAVELOG_DB_USER=wavelog
WAVELOG_DB_PASSWORD=wavelog
```

## Comandos úteis

Logs do app:

```bash
docker compose -f docker-compose.dev.yml logs -f wavelog
```

Shell no container:

```bash
docker compose -f docker-compose.dev.yml exec wavelog bash
```

Adminer (navegador do banco) em http://localhost:8087:

```bash
docker compose -f docker-compose.dev.yml --profile tools up -d
```

Parar:

```bash
docker compose -f docker-compose.dev.yml down
```

Apagar também o banco (volta ao instalador):

```bash
docker compose -f docker-compose.dev.yml down -v && rm -f application/config/docker/*.php install/.lock
```

## Testar uma atualização do upstream

```bash
git fetch upstream && git merge upstream/dev
```

As migrations do upstream rodam sozinhas no próximo acesso. As do fork rodam ao
abrir qualquer página `/br/...`.
