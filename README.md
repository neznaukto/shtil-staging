# Штиль — второй каталог СапСапыч

Веб-каталог снаряжения для воды: сапборды, каяки, катамараны, аксессуары и
автономные отопители. Склады: Балашиха, Владивосток, Москва (Котельники);
отправка по всей РФ.

- **Прод:** https://neznaukto.github.io/shtil/
- **Стенд (ветка `dev`):** https://neznaukto.github.io/shtil-staging/
- **Демо-режим (без сервера):** https://neznaukto.github.io/shtil/?demo=1

## Ветки

| Ветка | Назначение | Сайт | Версия |
|---|---|---|---|
| `main` | Прод | `neznaukto.github.io/shtil/` | `X.Y.Z`, тег `vX.Y.Z` |
| `dev` | Стенд и вся разработка | `neznaukto.github.io/shtil-staging/` | `X.Y.Z-dev.N` |

Деплой автоматический, GitHub Actions (`.github/workflows/deploy.yml`):

- push в `dev` → содержимое ветки уезжает в публичный репозиторий
  `neznaukto/shtil-staging`, его Pages обновляется;
- push в `main` или тег `v*.*.*` → сайт собирается и деплоится в Pages
  репозитория `neznaukto/shtil`;
- ручной запуск: Actions → «Deploy «Штиль»» → Run workflow, ветка `main`,
  поле `ref` — ветка или тег для деплоя (пусто — выбранная ветка; откат:
  указать тег предыдущего релиза).

GitHub Pages — один сайт на репозиторий, поэтому стенд живёт в отдельном
репозитории-приёмнике. Руками его не правят: он полностью перезаписывается из
`dev`.

## Что внутри

| Файл | Назначение |
|---|---|
| `index.html` | приложение целиком: вёрстка, стили, скрипт |
| `assets/logo.svg` | знак логотипа «солнце над тихой водой» |
| `VERSION` | текущая версия |
| `CHANGELOG.md` | что менялось в каждой версии |
| `_versions/<версия>/index.html` | снимок релиза (песочница) |
| `CONTRIBUTING.md` | процесс разработки, релиза и отката |

## Данные

Товары приходят с боевого моста Apps Script по JSONP:
`…/exec?api=products&w=bal|vld|kt&cb=<callback>`, заявки уходят на `api=order`.
Мост и CRM не входят в этот репозиторий и здесь не меняются. Без `?demo=1`
каталог всегда показывает живые данные; демо-режим встроен в `index.html`.

## Как выпускать обновление (кратко)

1. Ветка от `dev` → правки → merge в `dev`; Actions обновляет стенд.
2. Проверить стенд: https://neznaukto.github.io/shtil-staging/
3. Релиз: на `dev` поднять `VERSION` и `APP_VERSION` до `X.Y.Z`, добавить запись
   в `CHANGELOG.md` и снимок `_versions/X.Y.Z/index.html`.
4. Merge `dev` → `main`, поставить тег `vX.Y.Z`; Actions деплоит прод.
5. Проверить прод: https://neznaukto.github.io/shtil/

Подробно, включая откат и секреты, — в [CONTRIBUTING.md](CONTRIBUTING.md).
