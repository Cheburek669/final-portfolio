# AYDAR.DEV — Personal Portfolio

Готовый одностраничный сайт-портфолио на HTML, CSS и JavaScript.

## Как открыть
1. Распакуй архив.
2. Открой папку `aydar-portfolio`.
3. Запусти `index.html` в браузере (удобнее через Live Server в VS Code).

## Как добавить свои фотографии
- Фото для раздела About: положи файл в `assets` и назови `my-photo.jpg`.
- В `index.html` найди блок `about-photo-placeholder` и замени его на:
  `<img class="about-photo" src="assets/my-photo.jpg" alt="Айдар">`
- Для проектов Figma и Tilda замени соответствующие карточки-заглушки в разделе `#projects`, добавив свои изображения в `assets`.

## Что обязательно заменить перед публикацией
- `your-email@example.com` — на свой email (найди через Ctrl+H).
- При необходимости обнови ссылку GitHub.
- Проверь тексты и названия проектов.

## Публикация на GitHub Pages
Загрузи содержимое этой папки в новый GitHub-репозиторий. В Settings → Pages выбери Deploy from a branch, ветку `main` и папку `/ (root)`. Главный файл уже называется `index.html`.

## Структура
- `index.html` — содержимое сайта
- `style.css` — дизайн и адаптивность
- `script.js` — навигация, анимации и интерактивность
- `assets/` — изображения проектов
