# Simma Fit

Лендинг оздоровительного центра **Simma Fit** (Simma Hotel Spa & Water Park, Ташкент).

Редизайн страницы [simma.uz/ozdorovitelnyj-centr-simma-fit](https://simma.uz/ozdorovitelnyj-centr-simma-fit).

## Стек

- Один статический файл `index.html` — без сборки и зависимостей
- Шрифты: [Prata](https://fonts.google.com/specimen/Prata) (заголовки) + системный SF Pro (текст)
- Анимации: CSS + IntersectionObserver (reveal при скролле, Ken Burns в hero, marquee-лента)
- Изображения: фото центра + визуализации, сгенерированные Gemini (Nano Banana Pro), в `assets/img/`

## Запуск

Открыть `index.html` в браузере или поднять любой статический сервер:

```bash
python3 -m http.server 8080
```

## Структура

```
index.html        — страница целиком (разметка, стили, скрипты)
assets/img/       — оптимизированные изображения
```
