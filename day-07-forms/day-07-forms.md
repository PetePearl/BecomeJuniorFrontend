# 📚 Урок 7: Формы и элементы ввода

## 🎯 Что изучаем сегодня
Формы - это мост между пользователем и веб-приложением! Сегодня вы научитесь создавать различные поля ввода, кнопки и понимать, как данные отправляются на сервер. После этого урока вы сможете создавать формы регистрации, обратной связи, поиска и любые другие интерактивные элементы, которые собирают информацию от пользователей. Это критически важный навык - практически каждый сайт использует формы!

## 📋 План урока
- **Время:** 30-35 минут
- **Уровень:** Начальный
- **Необходимые знания:** Уроки 1-6 (основы HTML, структура документа, текстовые элементы)

## 📖 Термины урока
- **Форма (Form)** - контейнер для элементов ввода, который собирает данные от пользователя
- **Элемент ввода (Input)** - поле, куда пользователь вводит информацию (текст, выбор, файлы)
- **Атрибут (Attribute)** - дополнительная настройка элемента (name, type, placeholder)
- **Метод отправки (Method)** - способ отправки данных (GET или POST)
- **Действие формы (Action)** - URL, куда отправляются данные формы
- **Валидация (Validation)** - проверка правильности введенных данных
- **Placeholder** - подсказка внутри поля, которая исчезает при вводе
- **Label** - текстовая метка, связанная с полем ввода (важно для доступности)
- **Группировка полей** - объединение связанных полей для удобства пользователя
- **Доступность форм** - обеспечение работы форм для людей с ограниченными возможностями
- **Отправка данных** - процесс передачи информации из формы на сервер

## 💡 Основная часть

### Теория (15-20 минут)

**Базовая структура формы:**
```html
<form action="/submit-form" method="POST">
    <!-- Здесь будут поля ввода -->
    <input type="submit" value="Отправить">
</form>
```

**Разберем атрибуты формы:**
- **`action`** - куда отправлять данные (URL сервера)
- **`method`** - как отправлять:
  - `GET` - данные в URL (для поиска, фильтров)
  - `POST` - данные в тела запроса (для регистрации, платежей)

**Все виды контролов для форм и их назначение:**

**Текстовые поля:**
```html
<!-- Однострочный текст (основное поле для текста) -->
<input type="text" name="username" placeholder="Введите имя">

<!-- Многострочный текст (для длинных сообщений) -->
<textarea name="message" rows="4" cols="50"></textarea>

<!-- Пароль (скрывает ввод символов) -->
<input type="password" name="password">

<!-- Скрытое поле (для служебных данных) -->
<input type="hidden" name="token" value="abc123">

<!-- Поиск (специальное поле для поисковых запросов) -->
<input type="search" name="q">

<!-- Телефон (оптимизировано для ввода номеров) -->
<input type="tel" name="phone">

<!-- URL (валидация для веб-адресов) -->
<input type="url" name="website">
```

**Элементы выбора:**
```html
<!-- Чекбоксы (множественный выбор) -->
<input type="checkbox" name="subscribe" value="yes"> Подписаться

<!-- Радиокнопки (одиночный выбор из группы) -->
<input type="radio" name="gender" value="male"> Мужской
<input type="radio" name="gender" value="female"> Женский

<!-- Выпадающий список (одиночный выбор) -->
<select name="country">
    <option value="ru">Россия</option>
    <option value="us">США</option>
</select>

<!-- Множественный выбор в списке -->
<select name="colors" multiple>
    <option value="red">Красный</option>
    <option value="green">Зеленый</option>
</select>

<!-- Группировка option -->
<select name="car">
    <optgroup label="Немецкие">
        <option value="bmw">BMW</option>
        <option value="audi">Audi</option>
    </optgroup>
    <optgroup label="Японские">
        <option value="toyota">Toyota</option>
    </optgroup>
</select>
```

**Специальные поля:**
```html
<!-- Email (валидация формата email) -->
<input type="email" name="email">

<!-- Число (только цифры, можно указать min/max/step) -->
<input type="number" name="age" min="0" max="120">

<!-- Ползунок (выбор значения из диапазона) -->
<input type="range" name="volume" min="0" max="100">

<!-- Дата (выбор даты из календаря) -->
<input type="date" name="birthdate">

<!-- Время (выбор времени) -->
<input type="time" name="meeting-time">

<!-- Дата и время -->
<input type="datetime-local" name="event-time">

<!-- Неделя (выбор недели года) -->
<input type="week" name="week">

<!-- Месяц (выбор месяца) -->
<input type="month" name="month">

<!-- Цвет (выбор цвета из палитры) -->
<input type="color" name="favcolor">

<!-- Файл (загрузка файлов) -->
<input type="file" name="photo">

<!-- Несколько файлов -->
<input type="file" name="photos" multiple>
```

**Кнопки:**
```html
<!-- Кнопка отправки формы -->
<input type="submit" value="Отправить">

<!-- Альтернативный вариант кнопки -->
<button type="submit">Отправить</button>

<!-- Кнопка сброса формы -->
<input type="reset" value="Очистить">

<!-- Обычная кнопка (для JavaScript) -->
<input type="button" value="Нажми меня">

<!-- Кнопка с изображением -->
<input type="image" src="button.png" alt="Кнопка отправки">
```

**Дополнительные элементы:**
```html
<!-- Progress bar (отображение прогресса) -->
<progress value="70" max="100">70%</progress>

<!-- Meter (отображение значения в диапазоне) -->
<meter value="0.6">60%</meter>

<!-- Output (вывод计算结果) -->
<output name="result">0</output>

<!-- DataList (автозаполнение) -->
<input list="browsers" name="browser">
<datalist id="browsers">
    <option value="Chrome">
    <option value="Firefox">
    <option value="Safari">
</datalist>
```

**Группировка полей:**
```html
<fieldset>
    <legend>Контактная информация</legend>
    <!-- поля формы -->
</fieldset>
```

**Валидация и обязательные поля:**
```html
<!-- Обязательное поле -->
<input type="text" required>

<!-- Минимальная/максимальная длина -->
<input type="text" minlength="3" maxlength="20">

<!-- Паттерн (регулярное выражение) -->
<input type="text" pattern="[A-Za-z]{3}">

<!-- Автофокус -->
<input type="text" autofocus>

<!-- Отключение автозаполнения -->
<input type="text" autocomplete="off">

<!-- Только для чтения -->
<input type="text" readonly value="Нельзя изменить">

<!-- Отключенное поле -->
<input type="text" disabled value="Неактивно">
```

### Практика (10-15 минут)

Создайте файл `forms.html` в папке day-07:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Все элементы форм</title>
    <style>
        form {
            max-width: 800px;
            margin: 20px auto;
            padding: 20px;
            border: 1px solid #ddd;
            border-radius: 5px;
        }
        fieldset {
            margin: 20px 0;
            padding: 15px;
            border: 1px solid #aaa;
        }
        legend {
            font-weight: bold;
            padding: 0 10px;
        }
        label {
            display: block;
            margin: 10px 0 5px;
        }
        input, select, textarea {
            margin-bottom: 10px;
        }
    </style>
</head>
<body>
    <h1>Демонстрация всех элементов форм</h1>

    <form action="/submit" method="POST">
        <!-- Текстовые поля -->
        <fieldset>
            <legend>Текстовые поля</legend>
            
            <label>Текстовое поле: <input type="text" name="text" placeholder="Введите текст"></label>
            
            <label>Поле поиска: <input type="search" name="search" placeholder="Поиск..."></label>
            
            <label>Телефон: <input type="tel" name="phone" placeholder="+7 (999) 999-99-99"></label>
            
            <label>URL: <input type="url" name="url" placeholder="https://example.com"></label>
            
            <label>Пароль: <input type="password" name="password" placeholder="Пароль"></label>
            
            <label>Сообщение:
                <textarea name="message" rows="3" cols="50" placeholder="Введите сообщение"></textarea>
            </label>
        </fieldset>

        <!-- Элементы выбора -->
        <fieldset>
            <legend>Элементы выбора</legend>
            
            <label>Чекбоксы:</label>
            <label><input type="checkbox" name="option1" value="1"> Вариант 1</label>
            <label><input type="checkbox" name="option2" value="2"> Вариант 2</label>
            
            <label>Радиокнопки:</label>
            <label><input type="radio" name="gender" value="male"> Мужской</label>
            <label><input type="radio" name="gender" value="female"> Женский</label>
            
            <label>Выпадающий список:
                <select name="country">
                    <option value="">-- Выберите страну --</option>
                    <option value="ru">Россия</option>
                    <option value="us">США</option>
                    <option value="de">Германия</option>
                </select>
            </label>
            
            <label>Множественный выбор:
                <select name="colors" multiple size="3">
                    <option value="red">Красный</option>
                    <option value="green">Зеленый</option>
                    <option value="blue">Синий</option>
                </select>
            </label>
        </fieldset>

        <!-- Специальные поля -->
        <fieldset>
            <legend>Специальные поля</legend>
            
            <label>Email: <input type="email" name="email" placeholder="email@example.com"></label>
            
            <label>Число: <input type="number" name="age" min="0" max="120" step="1"></label>
            
            <label>Диапазон: <input type="range" name="volume" min="0" max="100"></label>
            
            <label>Дата: <input type="date" name="date"></label>
            
            <label>Время: <input type="time" name="time"></label>
            
            <label>Дата и время: <input type="datetime-local" name="datetime"></label>
            
            <label>Неделя: <input type="week" name="week"></label>
            
            <label>Месяц: <input type="month" name="month"></label>
            
            <label>Цвет: <input type="color" name="color"></label>
            
            <label>Файл: <input type="file" name="file"></label>
            
            <label>Несколько файлов: <input type="file" name="files" multiple></label>
        </fieldset>

        <!-- Дополнительные элементы -->
        <fieldset>
            <legend>Дополнительные элементы</legend>
            
            <label>Прогресс:
                <progress value="70" max="100">70%</progress>
            </label>
            
            <label>Измеритель:
                <meter value="0.6">60%</meter>
            </label>
            
            <label>Список подсказок:
                <input list="browsers" name="browser">
                <datalist id="browsers">
                    <option value="Chrome">
                    <option value="Firefox">
                    <option value="Safari">
                    <option value="Edge">
                    <option value="Opera">
                </datalist>
            </label>
        </fieldset>

        <!-- Кнопки -->
        <fieldset>
            <legend>Кнопки</legend>
            
            <input type="submit" value="Отправить форму">
            <input type="reset" value="Очистить форму">
            <input type="button" value="Обычная кнопка">
            <button type="submit">Кнопка button</button>
        </fieldset>
    </form>
</body>
</html>
```

**Задания:**
1. Сохраните файл и откройте через Live Server
2. Поэкспериментируйте с каждым типом поля
3. Попробуйте отправить форму и посмотрите, какие данные отправляются
4. Проверьте валидацию email и url полей
5. Протестируйте работу на мобильном устройстве (особенно date, time, color)
6. Попробуйте обязательные поля с атрибутом required

### Ключевые моменты
- Выбирайте правильный type для каждого типа данных
- Всегда связывайте label с полем через for/id для доступности
- Используйте семантические типы (email, tel, url) для мобильной оптимизации
- Группируйте связанные поля с fieldset/legend
- Добавляйте валидацию через required, pattern, min/max
- Тестируйте формы на разных устройствах

## 🔗 Дополнительные материалы
- [ ] [MDN: Формы в HTML](https://developer.mozilla.org/ru/docs/Learn/Forms)
- [ ] [Полное руководство по элементам форм](https://developer.mozilla.org/ru/docs/Web/HTML/Element#forms)
- [ ] [Валидация форм на стороне клиента](https://developer.mozilla.org/ru/docs/Learn/Forms/Form_validation)
- [ ] [Доступность веб-форм](https://developer.mozilla.org/ru/docs/Learn/Forms/Form_validation)
- [ ] [Стилизация форм](https://css-tricks.com/tag/forms/)

## ✅ Проверь себя
1. Какой type использовать для поля email?
2. В чем разница между checkbox и radio?
3. Как сделать выпадающий список с множественным выбором?
4. Как добавить автозаполнение для текстового поля?
5. Как сделать поле обязательным для заполнения?

## 🏆 Домашнее задание (опционально)
Создайте комплексную форму регистрации на мероприятие, включающую:
1. Личную информацию (текстовые поля)
2. Контактные данные (email, телефон)
3. Выбор типа участия (radio)
4. Выбор дополнительных опций (checkbox)
5. Дата и время мероприятия (date, time)
6. Комментарии (textarea)
7. Загрузка дополнительных материалов (file)
8. Кнопки отправки и сброса

Добавьте валидацию ко всем полям и проверьте работу формы.