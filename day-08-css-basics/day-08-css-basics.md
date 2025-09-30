# 📚 Урок 8: Введение в CSS и способы подключения стилей

## 🎯 Что изучаем сегодня
CSS превращает скучный HTML в красивые сайты! Сегодня вы узнаете, что такое CSS, зачем он нужен и как его подключить к HTML. После этого урока вы сможете изменить внешний вид любого элемента на странице - цвет, размер, шрифт. Это как научиться рисовать после того, как научились писать. Ваши сайты больше никогда не будут выглядеть скучно!

## 📋 План урока
- **Время:** 25-30 минут
- **Уровень:** Начальный
- **Необходимые знания:** Уроки 1-7 (HTML основы)

## 📖 Термины урока
- **CSS (Cascading Style Sheets)** - каскадные таблицы стилей, язык для оформления HTML
- **Стиль** - правило, которое меняет внешний вид элемента (цвет, размер и т.д.)
- **Селектор** - указатель на элемент, к которому применяется стиль
- **Свойство** - что именно мы меняем (color, font-size, background)
- **Значение** - на что меняем (red, 16px, blue)
- **Каскад** - принцип приоритета стилей (почему "каскадные")
- **Наследование** - когда дочерние элементы перенимают стили родителей
- **Inline стили** - стили прямо в HTML теге
- **Internal стили** - стили в теге `<style>` внутри HTML
- **External стили** - стили в отдельном .css файле
- **Правило CSS** - полная запись: селектор + свойство + значение

## 💡 Основная часть

### Теория (15 минут)

**Что такое CSS и зачем он нужен?**

Представьте, что HTML - это дом:
- **HTML** - стены, комнаты, двери (структура)
- **CSS** - краска, обои, мебель (оформление)
- **JavaScript** - электричество, водопровод (функциональность)

Без CSS все сайты выглядели бы как текст в Word - черный шрифт на белом фоне.

**Синтаксис CSS - как писать стили:**
```css
селектор {
    свойство: значение;
    свойство: значение;
}
```

**Реальный пример:**
```css
h1 {
    color: blue;        /* Цвет текста - синий */
    font-size: 32px;    /* Размер шрифта - 32 пикселя */
    text-align: center; /* Выравнивание - по центру */
}
```

**Разбираем по частям:**
- `h1` - селектор (ЧТО оформляем)
- `color` - свойство (ЧТО меняем)  
- `blue` - значение (НА ЧТО меняем)
- `;` - обязательная точка с запятой в конце
- `/* ... */` - комментарий (не влияет на код)

### Три способа подключения CSS

**1. Inline стили (встроенные) - прямо в HTML теге:**
```html
<p style="color: red; font-size: 20px;">Красный текст</p>
<div style="background: yellow;">Желтый фон</div>
```

**Плюсы:**
- Быстро для тестов
- Максимальный приоритет

**Минусы:**
- Смешивает HTML и CSS (плохо!)
- Нельзя переиспользовать
- Сложно поддерживать

**Когда использовать:** Почти никогда! Только для быстрых тестов.

**2. Internal стили (внутренние) - в теге `<style>` в `<head>`:**
```html
<!DOCTYPE html>
<html>
<head>
    <style>
        body {
            background-color: #f0f0f0;
            font-family: Arial, sans-serif;
        }
        
        h1 {
            color: navy;
            text-align: center;
        }
        
        p {
            line-height: 1.6;
            color: #333;
        }
    </style>
</head>
<body>
    <h1>Заголовок</h1>
    <p>Текст параграфа</p>
</body>
</html>
```

**Плюсы:**
- Все стили в одном файле с HTML
- Подходит для одностраничных сайтов
- Не нужно подключать внешний файл

**Минусы:**
- Увеличивает размер HTML
- Нельзя использовать на других страницах
- При многих страницах - дублирование кода

**Когда использовать:** Для простых одностраничных сайтов или email-писем.

**3. External стили (внешние) - отдельный .css файл:**

**styles.css:**
```css
/* Общие стили */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Arial', sans-serif;
    line-height: 1.6;
    color: #333;
}

/* Заголовки */
h1 {
    color: #2c3e50;
    margin-bottom: 20px;
}

/* Параграфы */
p {
    margin-bottom: 15px;
}

/* Ссылки */
a {
    color: #3498db;
    text-decoration: none;
}

a:hover {
    text-decoration: underline;
}
```

**index.html:**
```html
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <h1>Мой сайт</h1>
    <p>Контент страницы</p>
</body>
</html>
```

**Плюсы:**
- Разделение структуры (HTML) и оформления (CSS)
- Один CSS для многих страниц
- Кэширование браузером (быстрее загрузка)
- Легко поддерживать и изменять

**Минусы:**
- Дополнительный HTTP-запрос
- Нужно следить за путями к файлам

**Когда использовать:** ВСЕГДА для реальных проектов!

### Приоритет стилей (каскад)

**От слабого к сильному:**
1. Стили браузера по умолчанию
2. External стили (внешний файл)
3. Internal стили (в `<style>`)
4. Inline стили (в атрибуте style)
5. !important (перебивает всё)

**Пример конфликта стилей:**
```html
<!-- В external файле: p { color: blue; } -->
<!-- В internal стилях: p { color: green; } -->
<p style="color: red;">Какого цвета текст?</p>
<!-- Ответ: КРАСНОГО (inline самый сильный) -->
```

### Основные CSS свойства для начала

**Текст:**
```css
color: red;                  /* Цвет текста */
font-size: 16px;            /* Размер шрифта */
font-family: Arial;         /* Шрифт */
font-weight: bold;          /* Жирность */
text-align: center;         /* Выравнивание */
text-decoration: underline; /* Подчеркивание */
```

**Фон:**
```css
background-color: yellow;   /* Цвет фона */
background-image: url('img.jpg'); /* Картинка фоном */
```

**Размеры:**
```css
width: 100px;              /* Ширина */
height: 50px;              /* Высота */
padding: 10px;             /* Внутренний отступ */
margin: 20px;              /* Внешний отступ */
```

**Границы:**
```css
border: 1px solid black;   /* Рамка */
border-radius: 5px;        /* Скругление углов */
```

### Практика (15 минут)

Создайте два файла в папке day-08:

**index.html:**
```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Мой первый CSS</title>
    
    <!-- Internal стили для демонстрации -->
    <style>
        /* Сброс отступов браузера */
        * {
            margin: 0;
            padding: 0;
        }
        
        /* Стили для body */
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            padding: 20px;
        }
        
        /* Контейнер */
        .container {
            max-width: 800px;
            margin: 0 auto;
            background: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
    </style>
    
    <!-- Подключаем внешний CSS -->
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="container">
        <header>
            <h1>Добро пожаловать в мир CSS!</h1>
            <p class="subtitle">Сделаем веб красивым</p>
        </header>
        
        <nav>
            <a href="#" class="nav-link">Главная</a>
            <a href="#" class="nav-link">О нас</a>
            <a href="#" class="nav-link">Контакты</a>
        </nav>
        
        <main>
            <section class="intro">
                <h2>Что такое CSS?</h2>
                <p>CSS (Cascading Style Sheets) - это язык стилей, который делает HTML красивым.</p>
                <p>Без CSS все сайты выглядели бы как скучные документы.</p>
            </section>
            
            <section class="features">
                <h2>Что можно делать с CSS?</h2>
                <ul>
                    <li>Менять цвета и шрифты</li>
                    <li>Создавать макеты страниц</li>
                    <li>Добавлять анимации</li>
                    <li>Делать сайты адаптивными</li>
                </ul>
            </section>
            
            <section class="demo">
                <h2>Демонстрация стилей</h2>
                <div class="box box-red">Красная коробка</div>
                <div class="box box-green">Зеленая коробка</div>
                <div class="box box-blue">Синяя коробка</div>
                
                <button class="btn btn-primary">Главная кнопка</button>
                <button class="btn btn-secondary">Вторичная кнопка</button>
            </section>
            
            <!-- Пример inline стилей (не рекомендуется) -->
            <p style="color: purple; font-style: italic;">
                Этот текст использует inline стили (плохая практика!)
            </p>
        </main>
        
        <footer>
            <p>&copy; 2024 Мой первый CSS сайт</p>
        </footer>
    </div>
</body>
</html>
```

**styles.css:**
```css
/* === ЗАГОЛОВКИ === */
h1 {
    color: #2c3e50;
    font-size: 36px;
    text-align: center;
    margin-bottom: 10px;
    text-transform: uppercase;
    letter-spacing: 2px;
}

h2 {
    color: #34495e;
    font-size: 24px;
    margin-top: 30px;
    margin-bottom: 15px;
    border-bottom: 2px solid #3498db;
    padding-bottom: 5px;
}

/* === ТЕКСТ === */
p {
    line-height: 1.8;
    color: #555;
    margin-bottom: 15px;
}

.subtitle {
    text-align: center;
    font-size: 18px;
    color: #7f8c8d;
    font-style: italic;
}

/* === НАВИГАЦИЯ === */
nav {
    background: #3498db;
    padding: 15px;
    text-align: center;
    margin: 30px -30px;
}

.nav-link {
    color: white;
    text-decoration: none;
    padding: 10px 20px;
    margin: 0 5px;
    display: inline-block;
    border-radius: 5px;
    transition: background 0.3s;
}

.nav-link:hover {
    background: #2980b9;
}

/* === СПИСКИ === */
ul {
    margin-left: 20px;
}

li {
    color: #666;
    margin-bottom: 10px;
    list-style-type: square;
}

/* === КОРОБКИ === */
.box {
    width: 150px;
    height: 150px;
    display: inline-block;
    margin: 10px;
    text-align: center;
    line-height: 150px;
    color: white;
    font-weight: bold;
    border-radius: 10px;
    box-shadow: 0 3px 6px rgba(0,0,0,0.2);
}

.box-red {
    background: linear-gradient(135deg, #e74c3c, #c0392b);
}

.box-green {
    background: linear-gradient(135deg, #2ecc71, #27ae60);
}

.box-blue {
    background: linear-gradient(135deg, #3498db, #2980b9);
}

/* === КНОПКИ === */
.btn {
    padding: 12px 24px;
    margin: 10px 5px;
    border: none;
    border-radius: 5px;
    font-size: 16px;
    cursor: pointer;
    transition: all 0.3s;
    font-weight: bold;
    text-transform: uppercase;
}

.btn-primary {
    background: #3498db;
    color: white;
}

.btn-primary:hover {
    background: #2980b9;
    transform: translateY(-2px);
    box-shadow: 0 5px 15px rgba(52, 152, 219, 0.3);
}

.btn-secondary {
    background: #95a5a6;
    color: white;
}

.btn-secondary:hover {
    background: #7f8c8d;
    transform: translateY(-2px);
    box-shadow: 0 5px 15px rgba(149, 165, 166, 0.3);
}

/* === ФУТЕР === */
footer {
    margin-top: 50px;
    padding-top: 20px;
    border-top: 1px solid #ddd;
    text-align: center;
    color: #999;
}

/* === СЕКЦИИ === */
section {
    margin-bottom: 40px;
}

.intro {
    background: #ecf0f1;
    padding: 20px;
    border-left: 5px solid #3498db;
}

.features {
    background: #fff;
}

.demo {
    text-align: center;
    padding: 30px;
    background: #f8f9fa;
    border-radius: 10px;
}
```

**Задания:**
1. Создайте оба файла и откройте index.html через Live Server
2. Попробуйте изменить цвета в styles.css - страница обновится автоматически
3. Закомментируйте строку с `<link>` - увидите разницу без внешних стилей
4. Добавьте inline стиль к любому элементу - он перебьет все остальные
5. В DevTools (F12) попробуйте менять стили в реальном времени
6. Измените размер шрифта h1 на 48px
7. Поменяйте цвет кнопок на ваш любимый

### Ключевые моменты
- CSS делает HTML красивым
- Синтаксис: селектор { свойство: значение; }
- Три способа подключения: inline, internal, external
- External (внешний файл) - лучший способ для реальных проектов
- Inline стили имеют наивысший приоритет
- Всегда ставьте точку с запятой после каждого свойства
- Комментарии в CSS: /* текст */

## 🔗 Дополнительные материалы
- [ ] [MDN: Основы CSS](https://developer.mozilla.org/ru/docs/Learn/Getting_started_with_the_web/CSS_basics)
- [ ] [CSS Reference - все свойства](https://cssreference.io/)
- [ ] [Интерактивный учебник CSS](https://www.w3schools.com/css/)
- [ ] [Игра для изучения селекторов](https://flukeout.github.io/)
- [ ] [CSS Tricks - лучший блог про CSS](https://css-tricks.com/)

## ✅ Проверь себя
1. Что такое CSS и зачем он нужен?
2. Какие три способа подключения CSS вы знаете?
3. Какой способ подключения имеет наивысший приоритет?
4. Из чего состоит CSS правило?
5. Как написать комментарий в CSS?
6. Почему external стили лучше inline?

## 🏆 Домашнее задание (опционально)
Возьмите вашу HTML-страницу с резюме из урока 2 и:
1. Создайте файл styles.css
2. Подключите его к HTML
3. Добавьте стили:
   - Измените шрифт на Arial или Helvetica
   - Сделайте заголовки синими
   - Добавьте фоновый цвет для body
   - Сделайте ссылки красными, а при наведении - подчеркнутыми
   - Добавьте рамку вокруг всего резюме
   - Выровняйте заголовок по центру
1. Экспериментируйте с разными цветами и размерами!
2. Найдите в интернете информацию про "вес селекторов в css" и разберитесь как он считается. 