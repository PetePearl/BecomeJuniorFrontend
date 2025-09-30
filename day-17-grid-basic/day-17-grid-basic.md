# 📚 Урок 17: CSS Grid - основы

## 🎯 Что изучаем сегодня

CSS Grid - это революция в создании макетов! Сегодня вы освоите двумерную систему компоновки, которая позволяет создавать сложные макеты проще, чем когда-либо. После этого урока вы сможете создавать журнальные макеты, галереи изображений и сложные интерфейсы без костылей и хаков. Grid - это будущее веб-дизайна, которое уже наступило!

## 📋 План урока

- **Время:** 30-35 минут
- **Уровень:** Начальный-средний
- **Необходимые знания:** Уроки 8-14 (основы CSS, Box Model, Flexbox основы)

## 📖 Термины урока

- **Grid Container** - родительский элемент с `display: grid`
- **Grid Item** - прямые дети grid контейнера
- **Grid Line** - линии, разделяющие сетку (вертикальные и горизонтальные)
- **Grid Track** - пространство между двумя линиями (строка или колонка)
- **Grid Cell** - одна ячейка сетки (пересечение строки и колонки)
- **Grid Area** - прямоугольная область из одной или более ячеек
- **Explicit Grid** - явно заданная сетка через grid-template
- **Implicit Grid** - автоматически создаваемые строки/колонки
- **Fr (fraction)** - единица измерения "доля свободного пространства"
- **Gap** - промежуток между ячейками сетки

## 💡 Основная часть

### Теория (15-20 минут)

**Основы CSS Grid:**

```css
/* Создание Grid контейнера */
.container {
    display: grid;  /* или inline-grid */
}

/* Определение колонок и строк */
.container {
    display: grid;
    
    /* Колонки - 3 способа */
    grid-template-columns: 200px 200px 200px;  /* фиксированные */
    grid-template-columns: 1fr 1fr 1fr;        /* гибкие доли */
    grid-template-columns: repeat(3, 1fr);     /* сокращение */
    
    /* Строки */
    grid-template-rows: 100px 200px auto;
    
    /* Промежутки между ячейками */
    gap: 20px;              /* одинаковый везде */
    column-gap: 20px;       /* между колонками */
    row-gap: 10px;          /* между строками */
}
```

**Единицы измерения в Grid:**

```css
.container {
    display: grid;
    
    /* Различные единицы */
    grid-template-columns: 
        100px        /* фиксированный размер */
        25%          /* процент от контейнера */
        1fr          /* доля свободного места */
        auto         /* по содержимому */
        minmax(100px, 1fr)  /* минимум и максимум */
        min-content  /* минимальный размер содержимого */
        max-content; /* максимальный размер содержимого */
}

/* Fr (fraction) - самая важная единица */
.container {
    /* 1fr = одна доля свободного пространства */
    grid-template-columns: 1fr 2fr 1fr;
    /* Соотношение 1:2:1 (25%, 50%, 25%) */
}
```

**Функция repeat():**

```css
.container {
    /* Повторение значений */
    grid-template-columns: repeat(3, 1fr);
    /* То же, что: 1fr 1fr 1fr */
    
    /* Повторение паттернов */
    grid-template-columns: repeat(3, 1fr 2fr);
    /* Результат: 1fr 2fr 1fr 2fr 1fr 2fr */
    
    /* Auto-fill - заполнить контейнер */
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    
    /* Auto-fit - то же, но растягивает элементы */
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
}
```

**Размещение элементов:**

```css
/* Размещение по линиям сетки */
.item {
    grid-column-start: 1;   /* начало с линии 1 */
    grid-column-end: 3;     /* конец на линии 3 */
    grid-row-start: 1;
    grid-row-end: 2;
    
    /* Сокращенная запись */
    grid-column: 1 / 3;     /* с 1 по 3 линию */
    grid-row: 1 / 2;
    
    /* Еще короче */
    grid-area: 1 / 1 / 2 / 3;
    /* row-start / column-start / row-end / column-end */
}

/* Span - занять несколько ячеек */
.item {
    grid-column: span 2;    /* занять 2 колонки */
    grid-row: span 3;       /* занять 3 строки */
}

/* Отрицательные значения (с конца) */
.item {
    grid-column: 1 / -1;    /* от первой до последней линии */
}
```

**Именованные линии и области:**

```css
/* Именованные линии */
.container {
    display: grid;
    grid-template-columns: 
        [sidebar-start] 200px 
        [sidebar-end main-start] 1fr 
        [main-end];
    grid-template-rows:
        [header-start] 100px
        [header-end content-start] 1fr
        [content-end footer-start] 50px
        [footer-end];
}

.item {
    grid-column: sidebar-start / main-end;
    grid-row: header-start / content-end;
}

/* Именованные области */
.container {
    display: grid;
    grid-template-columns: 200px 1fr 200px;
    grid-template-rows: auto 1fr auto;
    grid-template-areas:
        "header header header"
        "sidebar main aside"
        "footer footer footer";
}

.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
.aside { grid-area: aside; }
.footer { grid-area: footer; }
```

**Выравнивание в Grid:**

```css
/* Выравнивание всех элементов в контейнере */
.container {
    /* По горизонтали */
    justify-items: start;    /* начало */
    justify-items: end;      /* конец */
    justify-items: center;   /* центр */
    justify-items: stretch;  /* растянуть (по умолчанию) */
    
    /* По вертикали */
    align-items: start;
    align-items: end;
    align-items: center;
    align-items: stretch;
    
    /* Выравнивание всей сетки в контейнере */
    justify-content: start;
    justify-content: end;
    justify-content: center;
    justify-content: space-between;
    justify-content: space-around;
    justify-content: space-evenly;
    
    align-content: start;
    align-content: end;
    align-content: center;
}

/* Выравнивание отдельного элемента */
.item {
    justify-self: start;
    justify-self: end;
    justify-self: center;
    justify-self: stretch;
    
    align-self: start;
    align-self: end;
    align-self: center;
    align-self: stretch;
}
```

**Автоматическое размещение:**

```css
.container {
    /* Направление заполнения */
    grid-auto-flow: row;        /* по строкам (по умолчанию) */
    grid-auto-flow: column;     /* по колонкам */
    grid-auto-flow: dense;      /* плотная упаковка */
    grid-auto-flow: row dense;  /* по строкам плотно */
    
    /* Размер автоматических треков */
    grid-auto-rows: 100px;      /* высота новых строк */
    grid-auto-columns: 1fr;     /* ширина новых колонок */
}
```

### Практика (15 минут)

Создайте файл `grid-basics.html` в папке day-17:

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CSS Grid - Основы</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            padding: 20px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
        }

        .demo-section {
            background: white;
            padding: 30px;
            margin-bottom: 30px;
            border-radius: 10px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        h2 {
            margin-bottom: 20px;
            color: #333;
        }

        /* Демо 1: Базовая сетка */
        .basic-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            grid-template-rows: 100px 100px;
            gap: 10px;
            margin-bottom: 20px;
        }

        .grid-item {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            border-radius: 5px;
        }

        /* Демо 2: Разные размеры колонок */
        .mixed-columns {
            display: grid;
            grid-template-columns: 200px 1fr 2fr;
            gap: 15px;
            margin-bottom: 20px;
        }

        .mixed-columns .grid-item {
            padding: 20px;
            min-height: 80px;
            background: #3498db;
        }

        /* Демо 3: Галерея с auto-fit */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 15px;
            margin-bottom: 20px;
        }

        .gallery-item {
            background: linear-gradient(45deg, #f093fb, #f5576c);
            aspect-ratio: 1;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 24px;
            border-radius: 10px;
            transition: transform 0.3s ease;
        }

        .gallery-item:hover {
            transform: scale(1.05);
        }

        /* Демо 4: Макет страницы */
        .page-layout {
            display: grid;
            grid-template-columns: 200px 1fr 150px;
            grid-template-rows: 60px 1fr 40px;
            grid-template-areas:
                "header header header"
                "sidebar main aside"
                "footer footer footer";
            gap: 10px;
            height: 400px;
        }

        .page-header {
            grid-area: header;
            background: #2c3e50;
        }

        .page-sidebar {
            grid-area: sidebar;
            background: #34495e;
        }

        .page-main {
            grid-area: main;
            background: #3498db;
        }

        .page-aside {
            grid-area: aside;
            background: #2980b9;
        }

        .page-footer {
            grid-area: footer;
            background: #2c3e50;
        }

        .page-layout > * {
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
        }

        /* Демо 5: Spanning элементов */
        .span-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            grid-template-rows: repeat(3, 80px);
            gap: 10px;
            margin-bottom: 20px;
        }

        .span-2-cols {
            grid-column: span 2;
            background: #e74c3c;
        }

        .span-2-rows {
            grid-row: span 2;
            background: #f39c12;
        }

        .span-both {
            grid-column: span 2;
            grid-row: span 2;
            background: #9b59b6;
        }

        /* Демо 6: Выравнивание */
        .alignment-grid {
            display: grid;
            grid-template-columns: repeat(3, 150px);
            grid-template-rows: repeat(2, 150px);
            gap: 15px;
            justify-content: center;
            margin-bottom: 20px;
        }

        .align-start {
            justify-self: start;
            align-self: start;
            width: 80px;
            height: 80px;
            background: #1abc9c;
        }

        .align-center {
            justify-self: center;
            align-self: center;
            width: 80px;
            height: 80px;
            background: #16a085;
        }

        .align-end {
            justify-self: end;
            align-self: end;
            width: 80px;
            height: 80px;
            background: #27ae60;
        }

        .align-stretch {
            background: #2ecc71;
        }

        /* Демо 7: Сложный макет журнала */
        .magazine-layout {
            display: grid;
            grid-template-columns: repeat(6, 1fr);
            grid-template-rows: repeat(4, 100px);
            gap: 15px;
        }

        .article-featured {
            grid-column: 1 / 4;
            grid-row: 1 / 3;
            background: linear-gradient(135deg, #667eea, #764ba2);
        }

        .article-side1 {
            grid-column: 4 / 7;
            grid-row: 1 / 2;
            background: #3498db;
        }

        .article-side2 {
            grid-column: 4 / 6;
            grid-row: 2 / 3;
            background: #e74c3c;
        }

        .article-side3 {
            grid-column: 6 / 7;
            grid-row: 2 / 3;
            background: #f39c12;
        }

        .article-bottom {
            grid-column: 1 / 7;
            grid-row: 3 / 5;
            background: #2c3e50;
        }

        .magazine-layout > * {
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            border-radius: 10px;
            font-size: 14px;
        }

        /* Демо 8: Minmax и адаптивность */
        .responsive-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
        }

        .responsive-card {
            background: white;
            border: 2px solid #ecf0f1;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .responsive-card h3 {
            color: #2c3e50;
            margin-bottom: 10px;
        }

        .responsive-card p {
            color: #7f8c8d;
            line-height: 1.6;
        }

        /* Вспомогательные стили */
        .info-box {
            background: #ecf0f1;
            padding: 15px;
            border-left: 4px solid #3498db;
            margin-bottom: 20px;
            border-radius: 5px;
        }

        code {
            background: #f4f4f4;
            padding: 2px 6px;
            border-radius: 3px;
            font-family: monospace;
            color: #e74c3c;
        }

        .grid-lines-demo {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            grid-template-rows: repeat(2, 100px);
            gap: 10px;
            position: relative;
            margin-bottom: 20px;
            padding: 20px;
            background: #f8f9fa;
            border-radius: 10px;
        }

        .grid-lines-demo::before {
            content: "Линии сетки пронумерованы от 1 до 4 (колонки) и от 1 до 3 (строки)";
            position: absolute;
            top: -25px;
            left: 0;
            font-size: 12px;
            color: #666;
        }

        .line-item {
            background: rgba(52, 152, 219, 0.3);
            border: 2px solid #3498db;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            color: #2c3e50;
        }

        .line-span {
            grid-column: 2 / 4;
            grid-row: 1 / 3;
            background: rgba(231, 76, 60, 0.3);
            border: 2px solid #e74c3c;
        }
    </style>
</head>
<body>
    <!-- Базовая сетка -->
    <section class="demo-section">
        <h2>1. Базовая сетка 3x2</h2>
        <div class="info-box">
            <code>grid-template-columns: repeat(3, 1fr);</code><br>
            <code>grid-template-rows: 100px 100px;</code>
        </div>
        <div class="basic-grid">
            <div class="grid-item">1</div>
            <div class="grid-item">2</div>
            <div class="grid-item">3</div>
            <div class="grid-item">4</div>
            <div class="grid-item">5</div>
            <div class="grid-item">6</div>
        </div>
    </section>

    <!-- Разные размеры колонок -->
    <section class="demo-section">
        <h2>2. Разные размеры колонок</h2>
        <div class="info-box">
            <code>grid-template-columns: 200px 1fr 2fr;</code>
        </div>
        <div class="mixed-columns">
            <div class="grid-item">200px</div>
            <div class="grid-item">1fr</div>
            <div class="grid-item">2fr</div>
        </div>
    </section>

    <!-- Автоматическая галерея -->
    <section class="demo-section">
        <h2>3. Адаптивная галерея</h2>
        <div class="info-box">
            <code>grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));</code>
            <br>Измените размер окна, чтобы увидеть адаптивность!
        </div>
        <div class="gallery-grid">
            <div class="gallery-item">📷</div>
            <div class="gallery-item">🎨</div>
            <div class="gallery-item">🎭</div>
            <div class="gallery-item">🎪</div>
            <div class="gallery-item">🎯</div>
            <div class="gallery-item">🎲</div>
        </div>
    </section>

    <!-- Макет страницы -->
    <section class="demo-section">
        <h2>4. Макет страницы с областями</h2>
        <div class="info-box">
            Используем <code>grid-template-areas</code> для создания семантического макета
        </div>
        <div class="page-layout">
            <div class="page-header">Header</div>
            <div class="page-sidebar">Sidebar</div>
            <div class="page-main">Main Content</div>
            <div class="page-aside">Aside</div>
            <div class="page-footer">Footer</div>
        </div>
    </section>

    <!-- Spanning элементов -->
    <section class="demo-section">
        <h2>5. Объединение ячеек (Spanning)</h2>
        <div class="info-box">
            Элементы могут занимать несколько строк или колонок с помощью <code>span</code>
        </div>
        <div class="span-grid">
            <div class="grid-item">1</div>
            <div class="grid-item span-2-cols">Span 2 колонки</div>
            <div class="grid-item">2</div>
            <div class="grid-item span-2-rows">Span<br>2<br>строки</div>
            <div class="grid-item">3</div>
            <div class="grid-item">4</div>
            <div class="grid-item">5</div>
            <div class="grid-item span-both">Span 2x2</div>
            <div class="grid-item">6</div>
        </div>
    </section>

    <!-- Выравнивание -->
    <section class="demo-section">
        <h2>6. Выравнивание элементов</h2>
        <div class="info-box">
            Каждый элемент может быть выровнен индивидуально
        </div>
        <div class="alignment-grid">
            <div class="grid-item align-start">Start</div>
            <div class="grid-item align-center">Center</div>
            <div class="grid-item align-end">End</div>
            <div class="grid-item align-stretch">Stretch (default)</div>
            <div class="grid-item align-center">Center</div>
            <div class="grid-item align-start">Start</div>
        </div>
    </section>

    <!-- Сложный макет -->
    <section class="demo-section">
        <h2>7. Журнальный макет</h2>
        <div class="info-box">
            Сложные макеты легко создаются с помощью линий сетки
        </div>
        <div class="magazine-layout">
            <div class="article-featured">Главная статья</div>
            <div class="article-side1">Статья 2</div>
            <div class="article-side2">Статья 3</div>
            <div class="article-side3">Статья 4</div>
            <div class="article-bottom">Нижняя секция</div>
        </div>
    </section>

    <!-- Линии сетки -->
    <section class="demo-section">
        <h2>8. Понимание линий сетки</h2>
        <div class="grid-lines-demo">
            <div class="line-item">1</div>
            <div class="line-span">grid-column: 2 / 4<br>grid-row: 1 / 3</div>
            <div class="line-item">2</div>
            <div class="line-item">3</div>
        </div>
    </section>

    <!-- Адаптивные карточки -->
    <section class="demo-section">
        <h2>9. Адаптивные карточки</h2>
        <div class="info-box">
            <code>repeat(auto-fit, minmax(200px, 1fr))</code> создает адаптивную сетку
        </div>
        <div class="responsive-grid">
            <div class="responsive-card">
                <h3>Карточка 1</h3>
                <p>Grid автоматически адаптируется под размер экрана</p>
            </div>
            <div class="responsive-card">
                <h3>Карточка 2</h3>
                <p>Минимальная ширина 200px, максимальная - 1fr</p>
            </div>
            <div class="responsive-card">
                <h3>Карточка 3</h3>
                <p>При уменьшении экрана карточки перестраиваются</p>
            </div>
            <div class="responsive-card">
                <h3>Карточка 4</h3>
                <p>Попробуйте изменить размер окна браузера!</p>
            </div>
        </div>
    </section>
</body>
</html>
```

**Задания:**

1. Откройте файл через Live Server
2. Измените размер окна браузера и посмотрите, как адаптируется галерея
3. В DevTools попробуйте изменить `grid-template-columns` в разных секциях
4. Добавьте новые элементы в сетки и посмотрите, как они размещаются
5. Измените `gap` значения и посмотрите на результат
6. Попробуйте изменить `grid-area` у элементов макета страницы

### Ключевые моменты

- Grid создает двумерную сетку (строки И колонки одновременно)
- `fr` - самая полезная единица для гибких макетов
- `repeat()` сокращает повторяющиеся значения
- `auto-fit` и `auto-fill` делают сетку адаптивной
- Элементы можно размещать по линиям или именованным областям
- `span` позволяет элементам занимать несколько ячеек
- Grid отлично сочетается с Flexbox для комплексных макетов

## 🔗 Дополнительные материалы

- [ ] [MDN: CSS Grid Layout](https://developer.mozilla.org/ru/docs/Web/CSS/CSS_Grid_Layout)
- [ ] [CSS Tricks: Полное руководство по Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [ ] [Grid Garden - игра для изучения Grid](https://cssgridgarden.com/#ru)
- [ ] [Grid by Example](https://gridbyexample.com/)
- [ ] [Генератор Grid макетов](https://grid.layoutit.com/)

## ✅ Проверь себя

1. В чем разница между `fr` и `%` единицами?
2. Как создать сетку с автоматическим количеством колонок?
3. Что делает `grid-template-areas`?
4. Как разместить элемент с 2 по 4 линию сетки?
5. В чем разница между `auto-fit` и `auto-fill`?

## 🏆 Домашнее задание (опционально)

Создайте адаптивный dashboard используя CSS Grid:

1. Header на всю ширину
2. Sidebar слева (фиксированная ширина на десктопе)
3. Основной контент справа
4. Сетка виджетов в основном контенте (разные размеры)
5. Footer внизу на всю ширину
6. На мобильных: sidebar сверху, одноколоночный макет

**Требования:**
- Используйте `grid-template-areas` для семантической структуры
- Виджеты должны быть разных размеров (используйте `span`)
- Минимум 6 виджетов в основном контенте
- Добавьте hover эффекты на виджеты
- Используйте `gap` для отступов между элементами

**Бонус:**
- Попробуйте создать адаптивную сетку виджетов с `repeat(auto-fit, minmax(200px, 1fr))`
- Добавьте анимацию появления элементов
- Используйте градиенты для фона виджетов

Удачи! 🚀