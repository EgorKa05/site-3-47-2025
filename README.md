# site-3-47-2025

Приложение **To-Do List** на чистом HTML/CSS/JavaScript.

## Что реализовано в To-Do
- Добавление задачи кнопкой и клавишей `Enter`.
- Валидация: нельзя добавить пустую задачу.
- Редактирование задачи (кнопка **Редактировать** → поле ввода → **Сохранить**).
- Удаление задачи.
- Отметка выполнения через чекбокс (с визуальным `line-through`).
- Сохранение задач в `localStorage` после каждого изменения.
- Восстановление задач из `localStorage` при открытии страницы.
- Фильтры задач: **Все / Активные / Выполненные**.
- Счётчик оставшихся задач и кнопка **Очистить выполненные**.

## Дополнительные функции
- Ограничение длины задачи: 100 символов.
- Приоритеты задач: высокий / средний / низкий + цветовая подсветка.
- Drag and drop для изменения порядка задач.

## Полезный референс
- MDN: React interactivity, filtering and conditional rendering  
  https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Frameworks_libraries/React_interactivity_filtering_conditional_rendering

## Публикация на GitHub Pages
В репозитории добавлен workflow: `.github/workflows/pages.yml`.

### Что сделать в GitHub
1. Запушить изменения в ветку `main` (или `master`).
2. В GitHub: **Settings → Pages → Source** выбрать **GitHub Actions**.
3. Убедиться, что workflow **Deploy static site to GitHub Pages** успешно выполнился.
4. Ссылка на сайт появится в разделе **Pages** и в логе workflow.
