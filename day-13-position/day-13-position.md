# 📚 Урок 13: Позиционирование элементов

## 🎯 Что изучаем сегодня

Позиционирование - это ваша суперсила для точного размещения элементов! Сегодня вы научитесь выводить элементы из обычного потока документа, создавать фиксированные меню, всплывающие окна и накладывать элементы друг на друга. После этого урока вы сможете разместить любой элемент точно там, где нужно - это откроет путь к созданию сложных интерфейсов!

## 📋 План урока

- **Время:** 30-35 минут
- **Уровень:** Начальный-средний
- **Необходимые знания:** Уроки 8-12 (основы CSS, Box Model)

## 📖 Термины урока

- **Поток документа (Document Flow)** - естественный порядок элементов на странице сверху вниз
- **Position** - CSS свойство для управления позиционированием
- **Static** - обычное положение элемента (по умолчанию)
- **Relative** - относительное позиционирование (относительно своего обычного места)
- **Absolute** - абсолютное позиционирование (относительно родителя)
- **Fixed** - фиксированное позиционирование (относительно окна браузера)
- **Sticky** - липкое позиционирование (комбинация relative и fixed)
- **Z-index** - порядок наложения элементов (какой сверху)
- **Top/Right/Bottom/Left** - свойства для смещения позиционированных элементов
- **Containing Block** - родительский элемент для абсолютного позиционирования

## 💡 Основная часть

### Теория (15-20 минут)

**Типы позиционирования:**

```css
/* 1. Static (по умолчанию) */
.static {
    position: static;
    /* Обычное положение в потоке
       top/right/bottom/left НЕ работают
       z-index НЕ работает */
}

/* 2. Relative (относительное) */
.relative {
    position: relative;
    top: 20px;    /* сдвиг вниз на 20px */
    left: 30px;   /* сдвиг вправо на 30px */
    /* Элемент сдвигается, НО его место в потоке сохраняется!
       Другие элементы ведут себя, как будто он на месте */
}

/* 3. Absolute (абсолютное) */
.absolute {
    position: absolute;
    top: 0;
    right: 0;
    /* Выпадает из потока!
       Позиционируется относительно ближайшего 
       позиционированного родителя (не static) */
}

/* 4. Fixed (фиксированное) */
.fixed {
    position: fixed;
    bottom: 20px;
    right: 20px;
    /* Выпадает из потока!
       Всегда относительно окна браузера
       Не двигается при прокрутке */
}

/* 5. Sticky (липкое) */
.sticky {
    position: sticky;
    top: 0;
    /* Ведет себя как relative, пока не достигнет края
       Затем "прилипает" как fixed */
}
```

**Детальный разбор каждого типа:**

**Position: Relative**

```css
/* Относительное позиционирование */
.card {
    position: relative;
    /* Теперь можно сдвигать */
    top: -10px;     /* вверх на 10px */
    bottom: 20px;   /* (игнорируется, если есть top) */
    left: 50px;     /* вправо на 50px */
    right: -30px;   /* (игнорируется, если есть left) */
}

/* Основное применение - создание контекста для absolute детей */
.parent {
    position: relative; /* не сдвигаем */
}

.parent .child {
    position: absolute; /* теперь позиционируется от .parent */
}
```

**Position: Absolute**

```css
/* Абсолютное позиционирование */
.modal {
    position: absolute;
    /* Способы позиционирования */
    
    /* 1. От углов */
    top: 0;
    left: 0;        /* верхний левый угол */
    
    /* 2. Центрирование */
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    
    /* 3. Растягивание на весь родитель */
    top: 0;
    right: 0;
    bottom: 0;
    left: 0;        /* или inset: 0; */
    
    /* 4. С отступами */
    top: 20px;
    right: 20px;
    bottom: 20px;
    left: 20px;     /* или inset: 20px; */
}

/* ВАЖНО: ищет ближайший позиционированный родитель */
.grandparent {              /* static - пропускается */
    .parent {
        position: relative;  /* найден! */
        .child {
            position: absolute;  /* позиционируется от .parent */
        }
    }
}
```

**Position: Fixed**

```css
/* Фиксированное позиционирование */
.header {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;       /* растянуть по ширине */
    height: 60px;
    /* Всегда вверху экрана при прокрутке */
}

/* Кнопка "Наверх" */
.back-to-top {
    position: fixed;
    bottom: 30px;
    right: 30px;
    /* Всегда в углу экрана */
}

/* Модальное окно */
.modal-overlay {
    position: fixed;
    inset: 0;       /* top: 0; right: 0; bottom: 0; left: 0; */
    background: rgba(0,0,0,0.5);
}
```

**Position: Sticky**

```css
/* Липкое позиционирование */
.sidebar {
    position: sticky;
    top: 20px;      /* где "прилипнет" */
    /* Прокручивается до top: 20px, затем фиксируется */
}

/* Липкие заголовки таблицы */
thead th {
    position: sticky;
    top: 0;
    background: white;
    z-index: 10;
}

/* ВАЖНО: работает только если у родителя есть высота для прокрутки */
```

**Z-index - управление слоями:**

```css
/* Z-index работает только с позиционированными элементами */
.layer1 {
    position: relative;
    z-index: 1;     /* нижний слой */
}

.layer2 {
    position: relative;
    z-index: 10;    /* средний слой */
}

.layer3 {
    position: relative;
    z-index: 100;   /* верхний слой */
}

/* Отрицательные значения - под обычными элементами */
.background {
    position: absolute;
    z-index: -1;
}

/* Создание контекста наложения */
.parent {
    position: relative;
    z-index: 1;     /* создает новый контекст */
}

.parent .child {
    z-index: 9999;  /* все равно будет под элементами вне .parent с z-index: 2 */
}
```

**Практические паттерны:**

```css
/* Центрирование по центру экрана */
.centered-modal {
    position: fixed;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
}

/* Overlay (затемнение фона) */
.overlay {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.7);
    z-index: 999;
}

/* Выпадающее меню */
.dropdown {
    position: relative;
}

.dropdown-menu {
    position: absolute;
    top: 100%;      /* прямо под родителем */
    left: 0;
    display: none;
}

.dropdown:hover .dropdown-menu {
    display: block;
}

/* Значок на углу карточки */
.card {
    position: relative;
}

.card .badge {
    position: absolute;
    top: -10px;
    right: -10px;
    background: red;
    border-radius: 50%;
}

/* Прижать элемент к низу контейнера */
.container {
    position: relative;
    min-height: 100vh;
    padding-bottom: 60px;
}

.footer {
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    height: 60px;
}
```

### Практика (10-15 минут)

Создайте файл `positioning.html` в папке day-13:

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Позиционирование элементов</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 200vh; /* Для демонстрации прокрутки */
            padding-top: 80px; /* Отступ для fixed header */
        }

        /* Fixed Header */
        .header {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            height: 60px;
            background: rgba(255, 255, 255, 0.95);
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            display: flex;
            align-items: center;
            padding: 0 30px;
            z-index: 1000;
            backdrop-filter: blur(10px);
        }

        .header h1 {
            font-size: 1.5rem;
            color: #333;
        }

        /* Container */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        /* Демонстрация Relative */
        .relative-demo {
            background: white;
            padding: 30px;
            margin-bottom: 30px;
            border-radius: 10px;
        }

        .relative-box {
            display: inline-block;
            width: 100px;
            height: 100px;
            margin: 10px;
            background: #3498db;
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 5px;
        }

        .shifted {
            position: relative;
            top: -20px;
            left: 20px;
            background: #e74c3c;
        }

        /* Демонстрация Absolute */
        .absolute-demo {
            background: white;
            padding: 30px;
            margin-bottom: 30px;
            border-radius: 10px;
            position: relative; /* Контекст для absolute детей */
            min-height: 300px;
        }

        .corner-badge {
            position: absolute;
            top: -10px;
            right: -10px;
            background: #e74c3c;
            color: white;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }

        .centered-absolute {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: #2ecc71;
            color: white;
            padding: 20px;
            border-radius: 10px;
        }

        .corner-positions {
            position: absolute;
            width: 60px;
            height: 60px;
            background: #9b59b6;
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 5px;
            font-size: 12px;
        }

        .top-left { top: 10px; left: 10px; }
        .top-right { top: 10px; right: 10px; }
        .bottom-left { bottom: 10px; left: 10px; }
        .bottom-right { bottom: 10px; right: 10px; }

        /* Sticky Demo */
        .sticky-demo {
            background: white;
            padding: 0;
            margin-bottom: 30px;
            border-radius: 10px;
            height: 400px;
            overflow-y: auto;
        }

        .sticky-header {
            position: sticky;
            top: 0;
            background: #3498db;
            color: white;
            padding: 15px 30px;
            z-index: 10;
        }

        .sticky-content {
            padding: 30px;
        }

        .sticky-content p {
            margin-bottom: 20px;
            line-height: 1.6;
        }

        /* Z-index Demo */
        .z-index-demo {
            background: white;
            padding: 30px;
            margin-bottom: 30px;
            border-radius: 10px;
            position: relative;
            height: 300px;
        }

        .z-box {
            position: absolute;
            width: 150px;
            height: 150px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            border: 3px solid white;
            border-radius: 10px;
        }

        .z-box1 {
            background: #e74c3c;
            top: 50px;
            left: 50px;
            z-index: 3;
        }

        .z-box2 {
            background: #3498db;
            top: 80px;
            left: 100px;
            z-index: 2;
        }

        .z-box3 {
            background: #2ecc71;
            top: 110px;
            left: 150px;
            z-index: 1;
        }

        /* Dropdown Menu */
        .dropdown-demo {
            background: white;
            padding: 30px;
            margin-bottom: 30px;
            border-radius: 10px;
        }

        .dropdown {
            position: relative;
            display: inline-block;
            margin-right: 20px;
        }

        .dropdown-button {
            background: #3498db;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
        }

        .dropdown-menu {
            position: absolute;
            top: 100%;
            left: 0;
            margin-top: 5px;
            background: white;
            border: 1px solid #ddd;
            border-radius: 5px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            min-width: 200px;
            display: none;
            z-index: 100;
        }

        .dropdown:hover .dropdown-menu {
            display: block;
        }

        .dropdown-menu a {
            display: block;
            padding: 10px 15px;
            color: #333;
            text-decoration: none;
            transition: background 0.3s;
        }

        .dropdown-menu a:hover {
            background: #f0f0f0;
        }

        /* Modal */
        .modal-demo {
            background: white;
            padding: 30px;
            margin-bottom: 30px;
            border-radius: 10px;
        }

        .show-modal {
            background: #e74c3c;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
        }

        .modal-overlay {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.7);
            display: none;
            z-index: 2000;
        }

        .modal-overlay.active {
            display: block;
        }

        .modal-content {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: white;
            padding: 30px;
            border-radius: 10px;
            max-width: 500px;
            width: 90%;
            box-shadow: 0 10px 40px rgba(0,0,0,0.3);
        }

        .close-modal {
            position: absolute;
            top: 10px;
            right: 10px;
            background: none;
            border: none;
            font-size: 24px;
            cursor: pointer;
            color: #999;
        }

        /* Back to top button */
        .back-to-top {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 50px;
            height: 50px;
            background: #e74c3c;
            color: white;
            border: none;
            border-radius: 50%;
            font-size: 20px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            z-index: 999;
            transition: transform 0.3s, background 0.3s;
        }

        .back-to-top:hover {
            transform: translateY(-5px);
            background: #c0392b;
        }

        /* Tooltip */
        .tooltip {
            position: relative;
            display: inline-block;
            color: #3498db;
            cursor: help;
            text-decoration: underline;
            text-decoration-style: dotted;
        }

        .tooltip-text {
            position: absolute;
            bottom: 125%;
            left: 50%;
            transform: translateX(-50%);
            background: #333;
            color: white;
            padding: 8px 12px;
            border-radius: 5px;
            white-space: nowrap;
            font-size: 14px;
            visibility: hidden;
            opacity: 0;
            transition: opacity 0.3s;
            z-index: 10;
        }

        .tooltip-text::after {
            content: "";
            position: absolute;
            top: 100%;
            left: 50%;
            transform: translateX(-50%);
            border: 5px solid transparent;
            border-top-color: #333;
        }

        .tooltip:hover .tooltip-text {
            visibility: visible;
            opacity: 1;
        }

        /* Info boxes */
        .info-box {
            background: #ecf0f1;
            padding: 15px;
            border-left: 4px solid #3498db;
            margin: 20px 0;
            border-radius: 5px;
        }

        h2 {
            color: #2c3e50;
            margin-bottom: 20px;
        }

        code {
            background: #f4f4f4;
            padding: 2px 6px;
            border-radius: 3px;
            font-family: monospace;
        }
    </style>
</head>
<body>
    <!-- Fixed Header -->
    <header class="header">
        <h1>📍 Позиционирование элементов CSS</h1>
    </header>

    <div class="container">
        <!-- Relative Positioning -->
        <section class="relative-demo">
            <h2>Position: Relative</h2>
            <div class="info-box">
                Элемент сдвигается относительно своего обычного положения, но место в потоке сохраняется
            </div>
            <div class="relative-box">Обычный</div>
            <div class="relative-box shifted">Сдвинут<br>top: -20px<br>left: 20px</div>
            <div class="relative-box">Обычный</div>
            <p style="margin-top: 20px;">Заметьте: соседние элементы не сдвигаются, место зарезервировано!</p>
        </section>

        <!-- Absolute Positioning -->
        <section class="absolute-demo">
            <h2>Position: Absolute</h2>
            <div class="info-box">
                Элементы позиционируются относительно этого контейнера с <code>position: relative</code>
            </div>
            <div class="corner-badge">NEW</div>
            <div class="corner-positions top-left">top-left</div>
            <div class="corner-positions top-right">top-right</div>
            <div class="corner-positions bottom-left">bot-left</div>
            <div class="corner-positions bottom-right">bot-right</div>
            <div class="centered-absolute">Центрирован через<br>top: 50%; left: 50%;<br>transform: translate(-50%, -50%);</div>
        </section>

        <!-- Sticky Positioning -->
        <section class="sticky-demo">
            <div class="sticky-header">
                <h3>Sticky заголовок - прокрутите вниз!</h3>
            </div>
            <div class="sticky-content">
                <p>Начните прокручивать этот блок вниз. Заголовок "прилипнет" к верху контейнера.</p>
                <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.</p>
                <p>Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.</p>
                <p>Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.</p>
                <p>Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
                <p>Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium.</p>
                <p>Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit.</p>
                <p>Продолжайте прокручивать...</p>
                <p>Neque porro quisquam est, qui dolorem ipsum quia dolor sit amet.</p>
            </div>
        </section>

        <!-- Z-index -->
        <section class="z-index-demo">
            <h2>Z-index - управление слоями</h2>
            <div class="info-box">
                Элементы с большим z-index отображаются поверх элементов с меньшим z-index
            </div>
            <div class="z-box z-box1">z-index: 3</div>
            <div class="z-box z-box2">z-index: 2</div>
            <div class="z-box z-box3">z-index: 1</div>
        </section>

        <!-- Dropdown Menu -->
        <section class="dropdown-demo">
            <h2>Выпадающее меню</h2>
            <div class="info-box">
                Наведите на кнопку, чтобы увидеть меню с <code>position: absolute</code>
            </div>
            
            <div class="dropdown">
                <button class="dropdown-button">Меню 1 ▼</button>
                <div class="dropdown-menu">
                    <a href="#" onclick="return false;">Пункт 1</a>
                    <a href="#" onclick="return false;">Пункт 2</a>
                    <a href="#" onclick="return false;">Пункт 3</a>
                </div>
            </div>

            <div class="dropdown">
                <button class="dropdown-button">Меню 2 ▼</button>
                <div class="dropdown-menu">
                    <a href="#" onclick="return false;">Опция A</a>
                    <a href="#" onclick="return false;">Опция B</a>
                    <a href="#" onclick="return false;">Опция C</a>
                </div>
            </div>
        </section>

        <!-- Modal -->
        <section class="modal-demo">
            <h2>Модальное окно</h2>
            <div class="info-box">
                Используется <code>position: fixed</code> для overlay и контента
            </div>
            <button class="show-modal" onclick="document.querySelector('.modal-overlay').classList.add('active')">
                Открыть модальное окно
            </button>
        </section>

        <!-- Tooltip -->
        <section class="dropdown-demo">
            <h2>Подсказки (Tooltip)</h2>
            <p>
                Наведите на 
                <span class="tooltip">
                    это слово
                    <span class="tooltip-text">Я подсказка с position: absolute!</span>
                </span> 
                или на 
                <span class="tooltip">
                    это
                    <span class="tooltip-text">Еще одна подсказка!</span>
                </span> 
                чтобы увидеть подсказку.
            </p>
        </section>
    </div>

    <!-- Modal Overlay -->
    <div class="modal-overlay" onclick="this.classList.remove('active')">
        <div class="modal-content" onclick="event.stopPropagation()">
            <button class="close-modal" onclick="document.querySelector('.modal-overlay').classList.remove('active')">✕</button>
            <h2>Модальное окно</h2>
            <p>Это модальное окно использует <code>position: fixed</code> для overlay и центрирования контента.</p>
            <p>Кликните на затемненную область или крестик, чтобы закрыть.</p>
        </div>
    </div>

    <!-- Back to Top Button -->
    <button class="back-to-top" onclick="window.scrollTo({top: 0, behavior: 'smooth'})">↑</button>

    <script>
        // Простой JavaScript для демонстрации
        // В реальных проектах используйте addEventListener
    </script>
</body>
</html>
```

**Задания:**

1. Откройте файл через Live Server
2. Прокрутите страницу и посмотрите, как работает fixed header и кнопка "Наверх"
3. В DevTools измените z-index у цветных квадратов
4. Попробуйте изменить position: absolute на position: fixed у corner-badge
5. Измените top/left значения у абсолютно позиционированных элементов
6. Добавьте position: relative к body и посмотрите, как изменится поведение absolute элементов

### Ключевые моменты

- Static - обычное положение, не реагирует на top/left/z-index
- Relative - сдвиг от обычного места, создает контекст для absolute детей
- Absolute - выпадает из потока, позиционируется от ближайшего positioned родителя
- Fixed - всегда относительно окна браузера, не двигается при прокрутке
- Sticky - гибрид relative и fixed, "прилипает" при прокрутке
- Z-index работает только с позиционированными элементами (не static)
- Для центрирования: top: 50%; left: 50%; transform: translate(-50%, -50%)

## 🔗 Дополнительные материалы

- [ ] [MDN: Позиционирование](https://developer.mozilla.org/ru/docs/Learn/CSS/CSS_layout/Positioning)
- [ ] [CSS Tricks: Позиционирование](https://css-tricks.com/almanac/properties/p/position/)
- [ ] [Интерактивная демонстрация позиционирования](https://codepen.io/carolineartz/full/ExKYjP)
- [ ] [Подробно о z-index и stacking context](https://developer.mozilla.org/ru/docs/Web/CSS/CSS_Positioning/Understanding_z_index)
- [ ] [Position: sticky полифилл для старых браузеров](https://github.com/wilddeer/stickyfill)

## ✅ Проверь себя

1. В чем разница между relative и absolute позиционированием?
2. Относительно чего позиционируется элемент с position: fixed?
3. Почему z-index не работает со static элементами?
4. Как центрировать элемент с position: absolute?
5. Когда использовать position: sticky?
6. Что происходит с местом элемента в потоке при position: absolute?

## 🏆 Домашнее задание (опционально)

Создайте лендинг с использованием всех типов позиционирования:

1. Фиксированная навигация вверху (position: fixed)
2. Липкий сайдбар с оглавлением (position: sticky)
3. Карточки товаров с значками "Новинка" в углу (position: absolute)
4. Всплывающие подсказки при наведении (position: absolute)
5. Модальное окно с затемнением фона (position: fixed)
6. Кнопка "Вернуться наверх" в правом нижнем углу
7. Используйте правильные z-index для наложения элементов

Убедитесь, что все интерактивные элементы работают корректно и не перекрывают друг друга.