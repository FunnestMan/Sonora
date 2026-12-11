# SONORA — личный музыкальный плеер

Мобильное PWA-приложение на чистом HTML, CSS и JavaScript. Оптимизировано под Android и может быть установлено на главный экран из поддерживаемого браузера.

## Что умеет

- Импортировать несколько аудиофайлов с устройства.
- Хранить музыкальные файлы локально в IndexedDB браузера.
- Искать треки и сортировать библиотеку.
- Добавлять музыку в избранное.
- Создавать, переименовывать и удалять плейлисты.
- Собирать очередь, включать перемешивание и повтор.
- Управлять воспроизведением, перемоткой и громкостью.
- Показывать системные медиакнопки Android там, где это поддерживается браузером.
- Использовать таймер сна и светлую тему.
- Работать офлайн после первого открытия и установки service worker.

## Запуск

PWA нужно открывать по HTTPS (или с localhost), а не двойным нажатием на `index.html`.

Самый простой вариант — загрузить содержимое папки на GitHub Pages, Netlify или другой статический HTTPS-хостинг. Серверная часть не нужна.

Для локального теста на компьютере можно запустить:

```bash
python -m http.server 8000
```

Затем открыть `http://localhost:8000` в браузере.

## Установка на Android

1. Открой опубликованный HTTPS-адрес в Chrome.
2. Нажми «Установить» в приложении, когда появится эта кнопка, либо меню Chrome → «Установить приложение» / «Добавить на главный экран».
3. Запусти SONORA с главного экрана и нажми «Добавить музыку».

## Хранение и ограничения

Аудиофайлы и плейлисты хранятся локально в хранилище браузера на этом устройстве. Очистка данных сайта удалит локальную библиотеку. Поддержка конкретных форматов зависит от Android и браузера. Приложение не предоставляет каталог потоковой музыки и не скачивает песни из интернета — оно проигрывает файлы, которые пользователь сам добавил.

## SONORA v2 update
- Animated vinyl record in the expanded player.
- Generated abstract cover art for tracks without embedded artwork. Covers are deterministic per track so they stay consistent after reload.
- Smooth volume fade-in on play and fade-out on pause / track changes (5 seconds by default; configurable in Sound / Appearance).
- Playback history, editable album metadata, and manually editable lyrics notes per track.
- Audio visualizer and 3-band equalizer (requires browser Web Audio support).
- Accent color presets plus a custom color picker.

After replacing files on GitHub, the service worker cache is versioned as v2. If the old interface remains visible, close the installed PWA completely and reopen it; if needed clear the site data/cache for the GitHub Pages site.
