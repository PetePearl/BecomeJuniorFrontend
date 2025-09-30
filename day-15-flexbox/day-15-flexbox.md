# 📚 Урок 15: Flexbox - основы

## 🎯 Что изучаем сегодня

Flexbox - это революция в создании макетов! Сегодня вы научитесь выстраивать элементы в ряд или колонку, центрировать содержимое всего одной строкой кода и создавать гибкие адаптивные макеты без сложных вычислений. После этого урока вы забудете о проблемах с выравниванием элементов и сможете создавать современные интерфейсы, которые отлично выглядят на любых экранах. Это один из самых важных навыков современного frontend-разработчика!

## 📋 План урока

- **Время:** 30-35 минут
- **Уровень:** Начальный
- **Необходимые знания:** Уроки 8-14 (CSS основы, селекторы, Box Model, позиционирование)

## 📖 Термины урока

- **Flexbox (Flexible Box)** - модуль CSS для создания гибких макетов в одном измерении (строка или столбец)
- **Flex-контейнер (Flex Container)** - родительский элемент с `display: flex`, который управляет расположением дочерних элементов
- **Flex-элемент (Flex Item)** - дочерний элемент внутри flex-контейнера, который можно гибко размещать
- **Главная ось (Main Axis)** - основное направление расположения элементов (горизонтальное при `row`, вертикальное при `column`)
- **Поперечная ось (Cross Axis)** - ось, перпендикулярная главной оси
- **Выравнивание (Alignment)** - размещение элементов вдоль осей контейнера
- **Распределение пространства** - как свободное место распределяется между элементами
- **Гибкость элементов** - способность элементов растягиваться или сжиматься
- **Перенос строк (Wrapping)** - перенос элементов на новую строку при нехватке места
- **Порядок элементов (Order)** - изменение визуального порядка без изменения HTML

## 💡 Основная часть

### Теория (15-20 минут)

**Что такое Flexbox и зачем он нужен?**

До Flexbox выравнивание элементов было настоящей головной болью:

- Центрирование требовало хаков с `margin: 0 auto` или `position: absolute`
- Создание колонок одинаковой высоты было почти невозможно
- Адаптивные макеты требовали сложных вычислений

Flexbox решает все эти проблемы элегантно и просто!

**Включение Flexbox:**

```css
.container {
    display: flex; /* Превращаем в flex-контейнер */
}
```

Теперь все прямые дети `.container` становятся flex-элементами и выстраиваются в ряд!

**Свойства КОНТЕЙНЕРА (родителя):**

**1. flex-direction - направление главной оси:**

```css
.container {
    display: flex;
    
    /* Варианты направления: */
    flex-direction: row;          /* → горизонтально (по умолчанию) */
    flex-direction: row-reverse;  /* ← горизонтально в обратном порядке */
    flex-direction: column;       /* ↓ вертикально */
    flex-direction: column-reverse; /* ↑ вертикально в обратном порядке */
}
```

**2. justify-content - выравнивание по ГЛАВНОЙ оси:**

```css
.container {
    display: flex;
    
    /* Где разместить элементы вдоль главной оси: */
    justify-content: flex-start;    /* В начале (по умолчанию) */
    justify-content: flex-end;      /* В конце */
    justify-content: center;        /* По центру */
    justify-content: space-between; /* Равномерно, крайние по краям */
    justify-content: space-around;  /* Равномерно с отступами по краям */
    justify-content: space-evenly;  /* Равномерно с одинаковыми отступами */
}
```

**3. align-items - выравнивание по ПОПЕРЕЧНОЙ оси:**

```css
.container {
    display: flex;
    height: 200px; /* Нужна высота для демонстрации */
    
    /* Где разместить элементы поперек главной оси: */
    align-items: stretch;     /* Растянуть на всю высоту (по умолчанию) */
    align-items: flex-start;  /* Прижать к верху */
    align-items: flex-end;    /* Прижать к низу */
    align-items: center;      /* По центру */
    align-items: baseline;    /* По базовой линии текста */
}
```

**4. flex-wrap - перенос элементов:**

```css
.container {
    display: flex;
    
    /* Что делать, если элементы не помещаются: */
    flex-wrap: nowrap;       /* Не переносить (по умолчанию) */
    flex-wrap: wrap;         /* Переносить на новую строку */
    flex-wrap: wrap-reverse; /* Переносить в обратном порядке */
}
```

**5. align-content - выравнивание СТРОК (при wrap):**

```css
.container {
    display: flex;
    flex-wrap: wrap;
    height: 300px;
    
    /* Как распределить строки: */
    align-content: flex-start;    /* Строки вверху */
    align-content: flex-end;      /* Строки внизу */
    align-content: center;        /* Строки по центру */
    align-content: space-between; /* Равномерно */
    align-content: space-around;  /* С отступами */
    align-content: stretch;       /* Растянуть строки */
}
```

**6. gap - отступы между элементами:**

```css
.container {
    display: flex;
    gap: 20px;        /* Отступ между всеми элементами */
    /* или отдельно: */
    row-gap: 10px;    /* Между строками */
    column-gap: 20px; /* Между столбцами */
}
```

**Свойства ЭЛЕМЕНТОВ (детей):**

**1. flex-grow - как расти:**

```css
.item {
    flex-grow: 0; /* Не расти (по умолчанию) */
    flex-grow: 1; /* Занять доступное место */
    flex-grow: 2; /* Расти в 2 раза больше других */
}
```

**2. flex-shrink - как сжиматься:**

```css
.item {
    flex-shrink: 1; /* Можно сжиматься (по умолчанию) */
    flex-shrink: 0; /* Не сжиматься */
    flex-shrink: 2; /* Сжиматься в 2 раза быстрее */
}
```

**3. flex-basis - базовый размер:**

```css
.item {
    flex-basis: auto;  /* Размер по содержимому (по умолчанию) */
    flex-basis: 200px; /* Фиксированный базовый размер */
    flex-basis: 25%;   /* Процент от контейнера */
}
```

**4. flex - сокращение для трех свойств:**

```css
.item {
    /* flex: grow shrink basis */
    flex: 0 1 auto;    /* По умолчанию */
    flex: 1;           /* То же что flex: 1 1 0 */
    flex: 1 0 200px;   /* Расти, не сжиматься, база 200px */
}
```

**5. align-self - индивидуальное выравнивание:**

```css
.item {
    align-self: auto;       /* Как у контейнера (по умолчанию) */
    align-self: flex-start; /* К началу поперечной оси */
    align-self: flex-end;   /* К концу поперечной оси */
    align-self: center;     /* По центру */
    align-self: stretch;    /* Растянуть */
}
```

**6. order - порядок отображения:**

```css
.item {
    order: 0;  /* По умолчанию */
    order: -1; /* Показать первым */
    order: 1;  /* Показать последним */
}
```

**Типичные паттерны использования:**

```css
/* Центрирование по обеим осям */
.center-all {
    display: flex;
    justify-content: center;
    align-items: center;
}

/* Равные колонки */
.equal-columns {
    display: flex;
}
.equal-columns > * {
    flex: 1;
}

/* Липкий футер */
.page {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}
.content {
    flex: 1;
}

/* Боковая панель + контент */
.layout {
    display: flex;
}
.sidebar {
    flex: 0 0 250px; /* Фиксированная ширина */
}
.main {
    flex: 1; /* Занять оставшееся место */
}
```

### Практика (10-15 минут)

Создайте файл `flexbox.html` в папке day-15:

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flexbox - основы</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
            background: #f0f0f0;
        }
        
        h2 {
            margin: 30px 0 15px;
            color: #333;
        }
        
        /* Базовые стили для демо */
        .demo-container {
            background: white;
            border: 2px solid #3498db;
            padding: 10px;
            margin-bottom: 20px;
            min-height: 150px;
        }
        
        .demo-item {
            background: #3498db;
            color: white;
            padding: 20px;
            margin: 5px;
            text-align: center;
            font-weight: bold;
        }
        
        /* === ДЕМО 1: Направления === */
        .flex-row {
            display: flex;
            flex-direction: row;
        }
        
        .flex-column {
            display: flex;
            flex-direction: column;
        }
        
        .flex-row-reverse {
            display: flex;
            flex-direction: row-reverse;
        }
        
        /* === ДЕМО 2: Выравнивание по главной оси === */
        .justify-start {
            display: flex;
            justify-content: flex-start;
        }
        
        .justify-center {
            display: flex;
            justify-content: center;
        }
        
        .justify-end {
            display: flex;
            justify-content: flex-end;
        }
        
        .justify-between {
            display: flex;
            justify-content: space-between;
        }
        
        .justify-around {
            display: flex;
            justify-content: space-around;
        }
        
        .justify-evenly {
            display: flex;
            justify-content: space-evenly;
        }
        
        /* === ДЕМО 3: Выравнивание по поперечной оси === */
        .align-start {
            display: flex;
            align-items: flex-start;
            height: 200px;
        }
        
        .align-center {
            display: flex;
            align-items: center;
            height: 200px;
        }
        
        .align-end {
            display: flex;
            align-items: flex-end;
            height: 200px;
        }
        
        .align-stretch {
            display: flex;
            align-items: stretch;
            height: 200px;
        }
        
        .align-stretch .demo-item {
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        /* === ДЕМО 4: Центрирование === */
        .perfect-center {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 200px;
        }
        
        .centered-content {
            background: #e74c3c;
            padding: 30px;
            border-radius: 10px;
        }
        
        /* === ДЕМО 5: Гибкие элементы === */
        .flex-grow-demo {
            display: flex;
        }
        
        .grow-0 { flex-grow: 0; }
        .grow-1 { flex-grow: 1; }
        .grow-2 { flex-grow: 2; }
        
        /* === ДЕМО 6: Практический пример - карточки === */
        .card-container {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
        }
        
        .card {
            flex: 1 1 300px; /* Растут, сжимаются, база 300px */
            background: white;
            border: 1px solid #ddd;
            border-radius: 8px;
            padding: 20px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }
        
        .card h3 {
            color: #333;
            margin-bottom: 10px;
        }
        
        .card p {
            color: #666;
            line-height: 1.6;
        }
        
        /* === ДЕМО 7: Навигация === */
        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: #2c3e50;
            padding: 15px 30px;
            border-radius: 5px;
        }
        
        .nav-brand {
            color: white;
            font-size: 24px;
            font-weight: bold;
        }
        
        .nav-menu {
            display: flex;
            gap: 30px;
            list-style: none;
        }
        
        .nav-menu a {
            color: white;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .nav-menu a:hover {
            color: #3498db;
        }
        
        /* === ДЕМО 8: Липкий футер === */
        .page-wrapper {
            display: flex;
            flex-direction: column;
            min-height: 400px;
            background: white;
            border: 1px solid #ddd;
        }
        
        .page-header {
            background: #3498db;
            color: white;
            padding: 20px;
        }
        
        .page-content {
            flex: 1;
            padding: 20px;
        }
        
        .page-footer {
            background: #34495e;
            color: white;
            padding: 20px;
            text-align: center;
        }
    </style>
</head>
<body>
    <h1>Flexbox - Демонстрация возможностей</h1>
    
    <h2>1. Направления (flex-direction)</h2>
    <p>flex-direction: row (по умолчанию)</p>
    <div class="demo-container flex-row">
        <div class="demo-item">1</div>
        <div class="demo-item">2</div>
        <div class="demo-item">3</div>
    </div>
    
    <p>flex-direction: column</p>
    <div class="demo-container flex-column">
        <div class="demo-item">1</div>
        <div class="demo-item">2</div>
        <div class="demo-item">3</div>
    </div>
    
    <p>flex-direction: row-reverse</p>
    <div class="demo-container flex-row-reverse">
        <div class="demo-item">1</div>
        <div class="demo-item">2</div>
        <div class="demo-item">3</div>
    </div>
    
    <h2>2. Выравнивание по главной оси (justify-content)</h2>
    <p>justify-content: flex-start</p>
    <div class="demo-container justify-start">
        <div class="demo-item">1</div>
        <div class="demo-item">2</div>
        <div class="demo-item">3</div>
    </div>
    
    <p>justify-content: center</p>
    <div class="demo-container justify-center">
        <div class="demo-item">1</div>
        <div class="demo-item">2</div>
        <div class="demo-item">3</div>
    </div>
    
    <p>justify-content: flex-end</p>
    <div class="demo-container justify-end">
        <div class="demo-item">1</div>
        <div class="demo-item">2</div>
        <div class="demo-item">3</div>
    </div>
    
    <p>justify-content: space-between</p>
    <div class="demo-container justify-between">
        <div class="demo-item">1</div>
        <div class="demo-item">2</div>
        <div class="demo-item">3</div>
    </div>
    
    <p>justify-content: space-around</p>
    <div class="demo-container justify-around">
        <div class="demo-item">1</div>
        <div class="demo-item">2</div>
        <div class="demo-item">3</div>
    </div>
    
    <p>justify-content: space-evenly</p>
    <div class="demo-container justify-evenly">
        <div class="demo-item">1</div>
        <div class="demo-item">2</div>
        <div class="demo-item">3</div>
    </div>
    
    <h2>3. Выравнивание по поперечной оси (align-items)</h2>
    <p>align-items: flex-start</p>
    <div class="demo-container align-start">
        <div class="demo-item">1</div>
        <div class="demo-item">2<br>Выше</div>
        <div class="demo-item">3</div>
    </div>
    
    <p>align-items: center</p>
    <div class="demo-container align-center">
        <div class="demo-item">1</div>
        <div class="demo-item">2<br>Выше</div>
        <div class="demo-item">3</div>
    </div>
    
    <p>align-items: flex-end</p>
    <div class="demo-container align-end">
        <div class="demo-item">1</div>
        <div class="demo-item">2<br>Выше</div>
        <div class="demo-item">3</div>
    </div>
    
    <p>align-items: stretch</p>
    <div class="demo-container align-stretch">
        <div class="demo-item">1</div>
        <div class="demo-item">2</div>
        <div class="demo-item">3</div>
    </div>
    
    <h2>4. Идеальное центрирование</h2>
    <div class="demo-container perfect-center">
        <div class="centered-content">
            Я в центре!
        </div>
    </div>
    
    <h2>5. Гибкость элементов (flex-grow)</h2>
    <p>flex-grow: 0, 1, 2</p>
    <div class="demo-container flex-grow-demo">
        <div class="demo-item grow-0">grow: 0</div>
        <div class="demo-item grow-1">grow: 1</div>
        <div class="demo-item grow-2">grow: 2</div>
    </div>
    
    <h2>6. Практический пример - Адаптивные карточки</h2>
    <div class="card-container">
        <div class="card">
            <h3>Карточка 1</h3>
            <p>Flexbox автоматически делает карточки одинаковой высоты и адаптивными.</p>
        </div>
        <div class="card">
            <h3>Карточка 2</h3>
            <p>При уменьшении экрана карточки автоматически перестроятся благодаря flex-wrap.</p>
        </div>
        <div class="card">
            <h3>Карточка 3</h3>
            <p>Используем flex: 1 1 300px для гибкого поведения.</p>
        </div>
    </div>
    
    <h2>7. Навигационная панель</h2>
    <nav class="navbar">
        <div class="nav-brand">LOGO</div>
        <ul class="nav-menu">
            <li><a href="#">Главная</a></li>
            <li><a href="#">О нас</a></li>
            <li><a href="#">Услуги</a></li>
            <li><a href="#">Контакты</a></li>
        </ul>
    </nav>
    
    <h2>8. Липкий футер</h2>
    <div class="page-wrapper">
        <header class="page-header">
            <h3>Шапка сайта</h3>
        </header>
        <main class="page-content">
            <p>Основной контент. Благодаря flex: 1 этот блок растягивается, прижимая футер к низу.</p>
        </main>
        <footer class="page-footer">
            Футер всегда внизу
        </footer>
    </div>
</body>
</html>
```

**Задания:**

1. Сохраните файл и откройте через Live Server
2. Изучите каждый пример, меняя значения в DevTools
3. Попробуйте изменить `flex-direction` с `row` на `column` и посмотрите, как меняется поведение `justify-content`
4. В примере с карточками измените размер окна браузера и наблюдайте адаптивность
5. Создайте свой пример с 5 элементами и выровняйте их по центру
6. Попробуйте комбинировать разные значения `justify-content` и `align-items`

### Ключевые моменты

- `display: flex` превращает элемент в flex-контейнер
- Главная ось определяется через `flex-direction`
- `justify-content` работает вдоль главной оси
- `align-items` работает вдоль поперечной оси
- Для центрирования используйте оба: `justify-content: center` и `align-items: center`
- `flex: 1` - самый простой способ сделать элементы равными
- `gap` лучше чем margin для отступов между элементами
- Flexbox одномерный - работает либо с рядом, либо с колонкой

## 🔗 Дополнительные материалы

- [ ] [MDN: Flexbox](https://developer.mozilla.org/ru/docs/Learn/CSS/CSS_layout/Flexbox)
- [ ] [CSS-Tricks: Полное руководство по Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [ ] [Flexbox Froggy - игра для изучения](https://flexboxfroggy.com/#ru)
- [ ] [Flexbox Defense - игра-башенная защита](http://www.flexboxdefense.com/)
- [ ] [Визуальная шпаргалка по Flexbox](https://flexbox.malven.co/)
- [ ] [Интерактивная песочница Flexbox](https://codepen.io/enxaneta/full/adLPwv/)

## ✅ Проверь себя

1. Как сделать элемент flex-контейнером?
2. В чем разница между `justify-content` и `align-items`?
3. Как центрировать элемент по обеим осям?
4. Что делает `flex: 1`?
5. Как изменить направление главной оси?
6. Что происходит с `justify-content` при `flex-direction: column`?
7. Как сделать отступы между flex-элементами?
8. Что делает `flex-wrap: wrap`?

## 🏆 Домашнее задание (опционально)

Создайте адаптивную страницу используя только Flexbox:

1. **Шапка сайта** с логотипом слева и меню справа
2. **Герой-секция** с центрированным заголовком и кнопкой
3. **Секция с 3 карточками** услуг (одинаковой высоты)
4. **Галерея** из 6 изображений (3 в ряд на десктопе, 2 на планшете, 1 на мобильном)
5. **Футер** с 3 колонками информации

**Требования:**

- Не используйте float или position для макета
- Все выравнивания только через Flexbox
- Сайт должен хорошо выглядеть на всех размерах экрана
- Используйте `gap` для отступов
- Примените минимум 5 разных значений `justify-content`

**Бонусное задание:** Пройдите игру [Flexbox Froggy](https://flexboxfroggy.com/#ru) полностью и сделайте скриншот финального уровня.