# Красная роза: сайт магазина в Minecraft

Файлы:
- `index.html`: сам сайт (каталог, корзина, поддержка)
- `config.js`: настройки (ссылка на Discord, координаты, список сотрудников)

## Как выложить на GitHub Pages (бесплатно)

1. Зайди на github.com и войди в аккаунт (или зарегистрируйся).
2. Нажми **+ → New repository**. Назови, например, `krasnaya-roza`. Поставь **Public**. Нажми **Create repository**.
3. На странице репозитория нажми **uploading an existing file**. Перетащи туда `index.html` и `config.js`. Внизу нажми **Commit changes**.
4. Открой **Settings → Pages**. В разделе **Build and deployment** выбери **Deploy from a branch**, ветку **main** и папку **/ (root)**. Нажми **Save**.
5. Подожди 1–2 минуты. Сайт будет по адресу `https://ТВОЙ_НИК.github.io/krasnaya-roza/`.

## Как менять сотрудников и ссылку на Discord

1. Открой репозиторий и файл `config.js`.
2. Нажми значок карандаша (Edit this file).
3. Добавь или удали строки в `staff`, вставь ссылку в `invite`.
4. Нажми **Commit changes**. Через минуту сайт обновится.

Чтобы дать другим людям право редактировать, добавь их в **Settings → Collaborators**.

## Как менять цены и товары

В `index.html` найди блок `var P=[` и поправь строки с товарами (поля `n` — название, `p` — цена, `d` — количество).

## Свой домен (по желанию)

Купи домен и укажи его в **Settings → Pages → Custom domain**.
