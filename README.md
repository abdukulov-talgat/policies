# App policies

Политики конфиденциальности (и в будущем другие документы) моих Android-приложений.
Публикуются через GitHub Pages: https://abdukulov-talgat.github.io/policies/

## Структура

```
index.html                    список приложений и ссылки на документы
assets/style.css              общий стиль всех страниц
<app>/privacy/index.html      политика на английском (ссылка для Google Play)
<app>/privacy/ru/index.html   то же на русском
```

Сейчас:

- `fileway/privacy/` → https://abdukulov-talgat.github.io/policies/fileway/privacy/
- `pingdolphin/privacy/` → https://abdukulov-talgat.github.io/policies/pingdolphin/privacy/

## Как добавить политику нового приложения

1. Скопировать папку `fileway/privacy` в `<новое-приложение>/privacy` и переписать текст под приложение
   (разрешения, SDK, дата вступления в силу).
2. Добавить приложение в список в `index.html`.
3. Закоммитить и запушить в `main` — GitHub Pages обновит сайт за минуту-две.

Обычный HTML без сборки; файл `.nojekyll` отключает обработку Jekyll.
