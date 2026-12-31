# Публикация сайта

Workflow: `deploy-pages.yml`.

## Однократная настройка

1. Откройте [Settings → Pages](https://github.com/RumanticK/rumantick.github.io/settings/pages).
2. В **Build and deployment → Source** выберите **GitHub Actions** вместо публикации из ветки.
3. Откройте **Actions → Deploy website to GitHub Pages → Run workflow**, выберите `main` и запустите публикацию.

SSH-ключ или отдельный токен в secrets не нужен: workflow использует встроенный `GITHUB_TOKEN` и OIDC.

## Следующие обновления

Измените файлы в `zrr/`, сделайте commit и push в `main`. Workflow автоматически проверит JSON и опубликует папку `zrr/`, сохраняя её путь в адресе сайта. Изменения самого workflow тоже запускают публикацию.

- Раздел: https://rumantick.github.io/zrr/
- Карта SDK: https://rumantick.github.io/zrr/sdk/s1_map.html

Ручной запуск доступен через **Actions → Deploy website to GitHub Pages → Run workflow**. Статус и ошибки видны в соответствующем запуске Actions. Пока публикация не завершена, на сайте может отображаться предыдущая версия.

При изменении `world_maps.json` обновите `WORLD_MAP_SEED` в `s1_map.html`, чтобы браузеры запросили новую копию карты.

Основа workflow: [официальный шаблон статического сайта GitHub Pages](https://github.com/actions/starter-workflows/blob/main/pages/static.yml).
