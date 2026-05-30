# Open Village — мокап сайта

Статический сайт-мокап openvillage.ru, отдаётся nginx из docker-образа.

## Локально

```sh
docker build -t openvillage .
docker run --rm -p 8080:80 openvillage
# http://localhost:8080
```

## Dokploy

1. New Application → Docker
2. Source: загрузить эту папку (или подключить git-репозиторий)
3. Build Type: Dockerfile (он в корне)
4. Port: 80
5. Health-check path: `/healthz`

## Структура

- `index.html` — главная страница
- `assets/` — фото, видео (4 варианта качества), лого, partner-лого
- `nginx.conf` — конфиг nginx с gzip, кэшем 30 дней на статику, поддержкой byte-range для mp4
- `Dockerfile` — `nginx:1.27-alpine`

## Особенности

- Видео отдаётся с `Accept-Ranges: bytes` — нужно для `<source media>` адаптива и seek
- HTML без кэша, остальное `immutable max-age=2592000`
- Health-check: `GET /healthz` → `200 ok`
