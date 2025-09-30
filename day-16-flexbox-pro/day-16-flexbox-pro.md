# 📚 Урок 16: Flexbox - продвинутые техники

## 🎯 Что изучаем сегодня

Вчера вы освоили основы Flexbox, а сегодня превратитесь в настоящих мастеров гибких макетов! Вы научитесь создавать сложные адаптивные интерфейсы, управлять переносом элементов, работать с вложенными flex-контейнерами и решать реальные задачи верстки. После этого урока вы сможете создавать профессиональные макеты, которые идеально адаптируются под любые экраны без медиа-запросов!

## 📋 План урока

- **Время:** 30-35 минут
- **Уровень:** Начальный/Средний
- **Необходимые знания:** Урок 15 (Flexbox основы)

## 📖 Термины урока

- **Многострочный flexbox** - контейнер с `flex-wrap: wrap`, где элементы переносятся на новые строки
- **Flex-flow** - сокращенное свойство для `flex-direction` и `flex-wrap`
- **Вложенные flex-контейнеры** - flex-элемент, который сам является flex-контейнером
- **Flex-basis vs width** - разница между базовым размером flex и обычной шириной
- **Min/max ограничения** - ограничения роста и сжатия flex-элементов
- **Auto margins** - автоматические отступы для выравнивания отдельных элементов
- **Соотношение сторон** - сохранение пропорций элементов при изменении размера
- **Отрицательный order** - использование отрицательных значений для изменения порядка
- **Flex-контекст** - область действия flex-свойств (только прямые дети)
- **Адаптивность без медиа-запросов** - создание отзывчивых макетов только с помощью flexbox

## 💡 Основная часть

### Теория (15-20 минут)

**Продвинутые свойства контейнера**

**1. flex-flow - два в одном:**

```css
.container {
    /* Вместо двух свойств: */
    flex-direction: row;
    flex-wrap: wrap;
    
    /* Можно написать одно: */
    flex-flow: row wrap;
    
    /* Варианты: */
    flex-flow: column nowrap;    /* Колонка без переноса */
    flex-flow: row-reverse wrap; /* Обратный ряд с переносом */
}
```

**2. align-content - управление многострочностью:**

```css
.container {
    display: flex;
    flex-wrap: wrap;
    height: 400px;
    align-content: space-between; /* Строки равномерно по высоте */
}
```

Важно: `align-content` работает ТОЛЬКО когда есть `flex-wrap: wrap` и несколько строк!

**Продвинутые техники с элементами**

**1. Гибкое управление размерами:**

```css
.item {
    /* Минимальный и максимальный размер */
    flex: 1;
    min-width: 200px;  /* Не сжиматься меньше 200px */
    max-width: 400px;  /* Не расти больше 400px */
}

/* Фиксированный элемент среди гибких */
.sidebar {
    flex: 0 0 250px;  /* Не расти, не сжиматься, 250px */
}

/* Элемент, который занимает оставшееся место */
.content {
    flex: 1 1 auto;   /* Расти, сжиматься, авто-размер */
}
```

**2. Автоматические отступы для выравнивания:**

```css
/* Прижать элемент к правому краю */
.item-right {
    margin-left: auto;
}

/* Центрировать элемент */
.item-center {
    margin: 0 auto;
}

/* Распределить пространство между элементами */
.item {
    margin: auto;
}
```

**3. Сохранение пропорций:**

```css
/* Квадратные карточки */
.square-card {
    flex: 1 1 200px;
    aspect-ratio: 1/1;  /* Соотношение сторон 1:1 */
}

/* 16:9 видео */
.video-container {
    flex: 1;
    aspect-ratio: 16/9;
}
```

**Паттерны для решения реальных задач**

**1. Святой Грааль макета (Holy Grail Layout):**

```css
/* HTML структура:
<div class="holy-grail">
    <header>Шапка</header>
    <div class="body">
        <nav>Навигация</nav>
        <main>Контент</main>
        <aside>Сайдбар</aside>
    </div>
    <footer>Футер</footer>
</div>
*/

.holy-grail {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

.body {
    display: flex;
    flex: 1;
}

nav {
    flex: 0 0 200px;   /* Фиксированная навигация */
    order: -1;         /* Показать первой */
}

main {
    flex: 1;           /* Основной контент растягивается */
}

aside {
    flex: 0 0 200px;   /* Фиксированный сайдбар */
}

/* На мобильных */
@media (max-width: 768px) {
    .body {
        flex-direction: column;
    }
    nav, aside {
        flex: 1 1 auto;
    }
}
```

**2. Адаптивная галерея без медиа-запросов:**

```css
.gallery {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.gallery-item {
    flex: 1 1 300px;  /* Минимум 300px, но могут расти */
    max-width: 500px; /* Не слишком большие на широких экранах */
}
```

**3. Карточки с выравниванием кнопки внизу:**

```css
.card {
    display: flex;
    flex-direction: column;
    height: 100%;
}

.card-content {
    flex: 1;  /* Контент занимает доступное место */
}

.card-footer {
    margin-top: auto;  /* Прижимается к низу */
}
```

**4. Навбар с разделением элементов:**

```css
.navbar {
    display: flex;
    align-items: center;
}

.nav-logo {
    margin-right: auto;  /* Отталкивает остальные элементы вправо */
}

/* или */

.nav-separator {
    flex: 1;  /* Занимает всё пространство между элементами */
}
```

**5. Вложенные flex-контейнеры:**

```css
/* Основной контейнер */
.dashboard {
    display: flex;
    height: 100vh;
}

/* Боковая панель - тоже flex */
.sidebar {
    display: flex;
    flex-direction: column;
    flex: 0 0 250px;
}

.sidebar-menu {
    flex: 1;
}

.sidebar-footer {
    margin-top: auto;
}

/* Основная область - тоже flex */
.main {
    display: flex;
    flex-direction: column;
    flex: 1;
}

.main-header {
    flex: 0 0 auto;
}

.main-content {
    flex: 1;
    overflow-y: auto;
}
```

**Трюки и хитрости:**

```css
/* Центрирование неизвестного количества элементов */
.center-unknown {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
}

/* Равная высота колонок */
.equal-height-container {
    display: flex;
    align-items: stretch;  /* По умолчанию */
}

/* Обратный порядок на мобильных */
@media (max-width: 768px) {
    .reverse-mobile {
        flex-direction: column-reverse;
    }
}

/* Скрытие элементов через order */
.hide-visually {
    order: 999;
    position: absolute;
    left: -9999px;
}
```

### Практика (10-15 минут)

Создайте файл `flexbox-advanced.html` в папке day-16:

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flexbox - продвинутые техники</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Arial, sans-serif;
            background: #f5f5f5;
            padding: 20px;
        }
        
        h2 {
            margin: 40px 0 20px;
            color: #2c3e50;
            border-bottom: 2px solid #3498db;
            padding-bottom: 10px;
        }
        
        /* === ДЕМО 1: Holy Grail Layout === */
        .holy-grail {
            display: flex;
            flex-direction: column;
            min-height: 500px;
            background: white;
            border: 1px solid #ddd;
            margin-bottom: 30px;
        }
        
        .holy-grail header,
        .holy-grail footer {
            background: #2c3e50;
            color: white;
            padding: 20px;
            text-align: center;
        }
        
        .holy-grail .body {
            display: flex;
            flex: 1;
        }
        
        .holy-grail nav {
            background: #3498db;
            color: white;
            padding: 20px;
            flex: 0 0 200px;
            order: -1;
        }
        
        .holy-grail main {
            flex: 1;
            padding: 20px;
            background: #ecf0f1;
        }
        
        .holy-grail aside {
            background: #95a5a6;
            color: white;
            padding: 20px;
            flex: 0 0 150px;
        }
        
        /* === ДЕМО 2: Адаптивные карточки === */
        .card-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .card {
            flex: 1 1 300px;
            max-width: 400px;
            background: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            display: flex;
            flex-direction: column;
        }
        
        .card-image {
            height: 200px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 24px;
            font-weight: bold;
        }
        
        .card-body {
            padding: 20px;
            flex: 1;
            display: flex;
            flex-direction: column;
        }
        
        .card-title {
            font-size: 20px;
            margin-bottom: 10px;
            color: #2c3e50;
        }
        
        .card-text {
            color: #7f8c8d;
            line-height: 1.6;
            flex: 1;
        }
        
        .card-button {
            margin-top: auto;
            padding: 10px 20px;
            background: #3498db;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            transition: background 0.3s;
        }
        
        .card-button:hover {
            background: #2980b9;
        }
        
        /* === ДЕМО 3: Навбар с авто-отступами === */
        .navbar-advanced {
            display: flex;
            align-items: center;
            background: #2c3e50;
            padding: 15px 30px;
            border-radius: 5px;
            margin-bottom: 30px;
        }
        
        .nav-logo {
            color: white;
            font-size: 24px;
            font-weight: bold;
            margin-right: auto;
        }
        
        .nav-item {
            color: white;
            text-decoration: none;
            padding: 10px 15px;
            transition: background 0.3s;
        }
        
        .nav-item:hover {
            background: rgba(255,255,255,0.1);
            border-radius: 5px;
        }
        
        .nav-button {
            margin-left: 20px;
            padding: 10px 20px;
            background: #e74c3c;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        
        /* === ДЕМО 4: Галерея с flex-wrap === */
        .gallery {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 30px;
        }
        
        .gallery-item {
            flex: 1 1 150px;
            max-width: calc(25% - 7.5px);
            aspect-ratio: 1;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            font-size: 24px;
            transition: transform 0.3s;
        }
        
        .gallery-item:hover {
            transform: scale(1.05);
        }
        
        /* === ДЕМО 5: Сложный dashboard === */
        .dashboard {
            display: flex;
            height: 600px;
            background: white;
            border: 1px solid #ddd;
            border-radius: 8px;
            overflow: hidden;
        }
        
        .dash-sidebar {
            display: flex;
            flex-direction: column;
            flex: 0 0 250px;
            background: #2c3e50;
            color: white;
        }
        
        .dash-sidebar-header {
            padding: 20px;
            background: rgba(0,0,0,0.2);
            font-weight: bold;
        }
        
        .dash-sidebar-menu {
            flex: 1;
            padding: 20px;
        }
        
        .dash-sidebar-item {
            padding: 10px;
            margin-bottom: 5px;
            background: rgba(255,255,255,0.1);
            border-radius: 5px;
            cursor: pointer;
            transition: background 0.3s;
        }
        
        .dash-sidebar-item:hover {
            background: rgba(255,255,255,0.2);
        }
        
        .dash-sidebar-footer {
            padding: 20px;
            background: rgba(0,0,0,0.2);
            margin-top: auto;
        }
        
        .dash-main {
            display: flex;
            flex-direction: column;
            flex: 1;
        }
        
        .dash-header {
            display: flex;
            align-items: center;
            padding: 20px;
            background: #ecf0f1;
            border-bottom: 1px solid #ddd;
        }
        
        .dash-content {
            flex: 1;
            padding: 20px;
            overflow-y: auto;
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            align-content: flex-start;
        }
        
        .dash-widget {
            flex: 1 1 200px;
            min-height: 150px;
            background: white;
            border: 1px solid #ddd;
            border-radius: 8px;
            padding: 20px;
            display: flex;
            flex-direction: column;
        }
        
        .widget-title {
            font-weight: bold;
            margin-bottom: 10px;
            color: #2c3e50;
        }
        
        .widget-value {
            font-size: 32px;
            color: #3498db;
            margin-top: auto;
        }
        
        /* === ДЕМО 6: Многострочный flex с align-content === */
        .multiline-demo {
            display: flex;
            flex-wrap: wrap;
            height: 300px;
            gap: 10px;
            background: white;
            border: 2px dashed #3498db;
            padding: 10px;
            margin-bottom: 30px;
        }
        
        .multiline-item {
            flex: 0 0 calc(33.333% - 7px);
            height: 60px;
            background: #3498db;
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 5px;
        }
        
        .align-content-between {
            align-content: space-between;
        }
        
        .align-content-around {
            align-content: space-around;
        }
        
        .align-content-center {
            align-content: center;
        }
        
        /* Адаптивность */
        @media (max-width: 768px) {
            .holy-grail .body {
                flex-direction: column;
            }
            
            .holy-grail nav,
            .holy-grail aside {
                flex: 1 1 auto;
                order: 0;
            }
            
            .gallery-item {
                max-width: calc(50% - 5px);
            }
            
            .dashboard {
                flex-direction: column;
                height: auto;
            }
            
            .dash-sidebar {
                flex: 1 1 auto;
            }
        }
    </style>
</head>
<body>
    <h1>Flexbox - Продвинутые техники</h1>
    
    <h2>1. Holy Grail Layout (Святой Грааль)</h2>
    <div class="holy-grail">
        <header>Header (Шапка)</header>
        <div class="body">
            <nav>Navigation (order: -1)</nav>
            <main>
                Main Content (flex: 1)
                <p>Основной контент растягивается и занимает всё доступное пространство</p>
            </main>
            <aside>Sidebar</aside>
        </div>
        <footer>Footer (Подвал)</footer>
    </div>
    
    <h2>2. Адаптивные карточки с кнопкой внизу</h2>
    <div class="card-grid">
        <div class="card">
            <div class="card-image">IMG</div>
            <div class="card-body">
                <h3 class="card-title">Карточка 1</h3>
                <p class="card-text">Короткий текст</p>
                <button class="card-button">Действие</button>
            </div>
        </div>
        <div class="card">
            <div class="card-image">IMG</div>
            <div class="card-body">
                <h3 class="card-title">Карточка 2</h3>
                <p class="card-text">Это карточка с более длинным текстом, чтобы показать, как кнопка всегда остается внизу благодаря margin-top: auto</p>
                <button class="card-button">Действие</button>
            </div>
        </div>
        <div class="card">
            <div class="card-image">IMG</div>
            <div class="card-body">
                <h3 class="card-title">Карточка 3</h3>
                <p class="card-text">Средний текст для демонстрации</p>
                <button class="card-button">Действие</button>
            </div>
        </div>
    </div>
    
    <h2>3. Навбар с автоматическими отступами</h2>
    <nav class="navbar-advanced">
        <div class="nav-logo">LOGO</div>
        <a href="#" class="nav-item">Главная</a>
        <a href="#" class="nav-item">О нас</a>
        <a href="#" class="nav-item">Услуги</a>
        <a href="#" class="nav-item">Контакты</a>
        <button class="nav-button">Войти</button>
    </nav>
    
    <h2>4. Адаптивная галерея с aspect-ratio</h2>
    <div class="gallery">
        <div class="gallery-item">1</div>
        <div class="gallery-item">2</div>
        <div class="gallery-item">3</div>
        <div class="gallery-item">4</div>
        <div class="gallery-item">5</div>
        <div class="gallery-item">6</div>
        <div class="gallery-item">7</div>
        <div class="gallery-item">8</div>
    </div>
    
    <h2>5. Сложный Dashboard с вложенными flex</h2>
    <div class="dashboard">
        <div class="dash-sidebar">
            <div class="dash-sidebar-header">Dashboard</div>
            <div class="dash-sidebar-menu">
                <div class="dash-sidebar-item">📊 Аналитика</div>
                <div class="dash-sidebar-item">👥 Пользователи</div>
                <div class="dash-sidebar-item">📦 Продукты</div>
                <div class="dash-sidebar-item">⚙️ Настройки</div>
            </div>
            <div class="dash-sidebar-footer">
                © 2024
            </div>
        </div>
        <div class="dash-main">
            <div class="dash-header">
                <h3 style="margin-right: auto;">Обзор</h3>
                <button style="padding: 10px 20px;">Обновить</button>
            </div>
            <div class="dash-content">
                <div class="dash-widget">
                    <div class="widget-title">Продажи</div>
                    <div class="widget-value">₽125K</div>
                </div>
                <div class="dash-widget">
                    <div class="widget-title">Пользователи</div>
                    <div class="widget-value">1,234</div>
                </div>
                <div class="dash-widget">
                    <div class="widget-title">Заказы</div>
                    <div class="widget-value">89</div>
                </div>
                <div class="dash-widget">
                    <div class="widget-title">Конверсия</div>
                    <div class="widget-value">3.2%</div>
                </div>
            </div>
        </div>
    </div>
    
    <h2>6. Многострочный flex с align-content</h2>
    <p>align-content: space-between</p>
    <div class="multiline-demo align-content-between">
        <div class="multiline-item">1</div>
        <div class="multiline-item">2</div>
        <div class="multiline-item">3</div>
        <div class="multiline-item">4</div>
        <div class="multiline-item">5</div>
        <div class="multiline-item">6</div>
    </div>
    
    <p>align-content: center</p>
    <div class="multiline-demo align-content-center">
        <div class="multiline-item">1</div>
        <div class="multiline-item">2</div>
        <div class="multiline-item">3</div>
        <div class="multiline-item">4</div>
        <div class="multiline-item">5</div>
        <div class="multiline-item">6</div>
    </div>
</body>
</html>
```

**Задания:**

1. Сохраните файл и откройте через Live Server
2. Измените размер окна браузера и наблюдайте адаптивность всех элементов
3. В Holy Grail попробуйте изменить `order` у навигации на 1
4. В карточках удалите `margin-top: auto` у кнопки и посмотрите разницу
5. В dashboard попробуйте добавить больше виджетов
6. Измените `align-content` в последнем примере на другие значения

### Ключевые моменты

- `margin: auto` во flexbox работает иначе - выравнивает элементы
- Вложенные flex-контейнеры позволяют создавать сложные макеты
- `flex-basis` предпочтительнее `width` для flex-элементов
- `align-content` работает только с многострочными контейнерами
- `aspect-ratio` отлично работает с flexbox для сохранения пропорций
- Комбинируйте `min-width/max-width` с `flex` для точного контроля
- `order` позволяет менять порядок без изменения HTML

## 🔗 Дополнительные материалы

- [ ] [Flexbox Patterns - готовые решения](https://flexboxpatterns.com/)
- [ ] [Solved by Flexbox - решения распространенных проблем](https://philipwalton.github.io/solved-by-flexbox/)
- [ ] [A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [ ] [Flexbox в примерах](https://tpverstak.ru/flex-cheatsheet/)

## ✅ Проверь себя

1. Как прижать элемент к правому краю с помощью margin?
2. В чем разница между `align-items` и `align-content`?
3. Как сделать Holy Grail Layout с помощью flexbox?
4. Что делает `flex: 1 1 300px`?
5. Как работает `margin-top: auto` во flex-контейнере?
6. Можно ли использовать flexbox внутри flexbox?
7. Как сохранить пропорции элементов при изменении размера?
8. Что лучше использовать: `width` или `flex-basis`?

## 🏆 Домашнее задание (опционально)

Создайте адаптивный интерфейс интернет-магазина используя продвинутые техники Flexbox:

1. **Header** с логотипом, поиском и корзиной
2. **Фильтры слева** (collapse на мобильных)
3. **Сетка товаров** (4 колонки → 3 → 2 → 1)
4. **Карточка товара** с изображением, названием, ценой и кнопкой (кнопка всегда внизу)
5. **Пагинация** с номерами страниц по центру
6. **Footer** с 4 колонками информации

**Требования:**

- Используйте вложенные flex-контейнеры
- Примените `margin: auto` для выравнивания
- Используйте `order` для изменения порядка на мобильных
- Добавьте `min-width` и `max-width` для контроля размеров
- Реализуйте без медиа-запросов (кроме скрытия фильтров)