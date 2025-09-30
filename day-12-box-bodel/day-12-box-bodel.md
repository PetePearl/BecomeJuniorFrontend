# 📚 Урок 12: Box Model и размеры элементов

## 🎯 Что изучаем сегодня

Box Model - это фундамент понимания CSS! Сегодня вы узнаете главный секрет: каждый элемент на странице - это прямоугольная коробка. Вы научитесь управлять размерами, отступами и границами элементов. После этого урока вы сможете точно контролировать расположение элементов и понимать, почему иногда элементы занимают больше места, чем ожидалось. Это знание решит 90% проблем с версткой!

## 📋 План урока

- **Время:** 25-30 минут
- **Уровень:** Начальный
- **Необходимые знания:** Уроки 8-11 (основы CSS, селекторы, цвета и фоны)

## 📖 Термины урока

- **Box Model** - модель коробки, описывает структуру любого HTML элемента как прямоугольник
- **Content (Контент)** - само содержимое элемента (текст, изображение)
- **Padding (Внутренний отступ)** - пространство между содержимым и границей элемента
- **Border (Граница/Рамка)** - видимая граница вокруг элемента
- **Margin (Внешний отступ)** - пространство между элементом и соседними элементами
- **Width/Height** - ширина и высота элемента
- **Box-sizing** - правило подсчета размеров элемента (включать ли padding и border)
- **Overflow** - что делать, если содержимое не помещается в элемент
- **Display** - тип отображения элемента (блочный, строчный и др.)
- **Блочный элемент** - занимает всю доступную ширину, начинается с новой строки
- **Строчный элемент** - занимает только необходимое место, идет в строку с другими
- **Min/Max размеры** - минимальные и максимальные ограничения размеров

## 💡 Основная часть

### Теория (15-20 минут)

**Box Model - анатомия каждого элемента:**

Представьте подарочную коробку:

1. **Content** - сам подарок внутри
2. **Padding** - мягкий наполнитель вокруг подарка
3. **Border** - стенки коробки
4. **Margin** - расстояние до других коробок на полке

```css
/* Визуальная структура Box Model */
.element {
    /* Содержимое */
    width: 200px;
    height: 100px;
    
    /* Внутренний отступ */
    padding: 20px;
    
    /* Граница */
    border: 5px solid black;
    
    /* Внешний отступ */
    margin: 10px;
}

/* Итоговый размер элемента:
   Ширина = 200 + (20*2) + (5*2) = 250px
   Высота = 100 + (20*2) + (5*2) = 150px
   Плюс margin по 10px с каждой стороны */
```

**Детальный разбор каждой части:**

**1. Content (Содержимое):**

```css
.box {
    /* Фиксированные размеры */
    width: 300px;
    height: 200px;
    
    /* В процентах от родителя */
    width: 50%;
    height: 100%;
    
    /* Viewport units (от размера окна) */
    width: 50vw;  /* 50% ширины окна */
    height: 50vh; /* 50% высоты окна */
    
    /* Автоматические размеры */
    width: auto;  /* по содержимому */
    height: auto; /* по содержимому */
    
    /* Минимальные и максимальные размеры */
    min-width: 200px;
    max-width: 800px;
    min-height: 100px;
    max-height: 500px;
}
```

**2. Padding (Внутренние отступы):**

```css
/* Одинаковый со всех сторон */
.box {
    padding: 20px;
}

/* Разный для каждой стороны */
.box {
    padding-top: 10px;
    padding-right: 20px;
    padding-bottom: 10px;
    padding-left: 20px;
}

/* Сокращенная запись */
.box {
    /* Вертикаль | Горизонталь */
    padding: 10px 20px;
    
    /* Верх | Горизонталь | Низ */
    padding: 10px 20px 30px;
    
    /* Верх | Право | Низ | Лево (по часовой стрелке) */
    padding: 10px 20px 30px 40px;
}

/* В процентах (от ширины родителя!) */
.box {
    padding: 5%;
}
```

**3. Border (Граница):**

```css
/* Полная запись */
.box {
    border-width: 2px;
    border-style: solid;
    border-color: blue;
}

/* Сокращенная запись */
.box {
    border: 2px solid blue;
}

/* Разные стили границ */
.box {
    border-style: solid;    /* сплошная */
    border-style: dashed;   /* пунктирная */
    border-style: dotted;   /* точечная */
    border-style: double;   /* двойная */
    border-style: groove;   /* вдавленная */
    border-style: ridge;    /* выпуклая */
    border-style: inset;    /* вдавленный блок */
    border-style: outset;   /* выпуклый блок */
    border-style: none;     /* без границы */
}

/* Разные границы для разных сторон */
.box {
    border-top: 2px solid red;
    border-right: 3px dashed green;
    border-bottom: 1px dotted blue;
    border-left: 5px double orange;
}

/* Скругленные углы */
.box {
    border-radius: 10px;           /* все углы */
    border-radius: 50%;            /* круг/овал */
    border-radius: 10px 20px;      /* разные для углов */
    border-radius: 10px 20px 30px 40px; /* каждый угол */
}
```

**4. Margin (Внешние отступы):**

```css
/* Аналогично padding */
.box {
    margin: 20px;                    /* все стороны */
    margin: 10px 20px;              /* вертикаль | горизонталь */
    margin: 10px 20px 30px;         /* верх | горизонталь | низ */
    margin: 10px 20px 30px 40px;    /* по часовой стрелке */
}

/* Отдельные стороны */
.box {
    margin-top: 20px;
    margin-right: auto;  /* автоматический отступ */
    margin-bottom: 20px;
    margin-left: auto;   /* центрирование по горизонтали! */
}

/* Центрирование блока */
.centered {
    width: 500px;
    margin: 0 auto;  /* 0 сверху/снизу, auto слева/справа */
}

/* Отрицательные margin (наложение) */
.overlap {
    margin-top: -20px;  /* поднять элемент вверх */
}

/* Схлопывание margin (важно!) */
/* Вертикальные margin соседних элементов схлопываются! */
/* Если у одного margin-bottom: 20px, а у другого margin-top: 30px,
   то между ними будет 30px (максимальный), а не 50px! */
```

**Box-sizing - революция в подсчете размеров:**

```css
/* По умолчанию (content-box) */
.old-way {
    box-sizing: content-box;  /* значение по умолчанию */
    width: 200px;
    padding: 20px;
    border: 5px solid;
    /* Реальная ширина = 200 + 40 + 10 = 250px */
}

/* Современный способ (border-box) */
.modern-way {
    box-sizing: border-box;  /* padding и border включены в width! */
    width: 200px;
    padding: 20px;
    border: 5px solid;
    /* Реальная ширина = 200px (padding и border внутри) */
}

/* Применить ко всем элементам (рекомендуется!) */
* {
    box-sizing: border-box;
}
```

**Display - типы отображения:**

```css
/* Блочный элемент */
.block {
    display: block;
    /* - Занимает всю ширину
       - Начинается с новой строки
       - Можно задавать width/height
       - Примеры: div, p, h1-h6, section */
}

/* Строчный элемент */
.inline {
    display: inline;
    /* - Занимает только нужное место
       - Идет в строку с другими
       - НЕЛЬЗЯ задать width/height
       - Vertical padding/margin не работают правильно
       - Примеры: span, a, strong, em */
}

/* Строчно-блочный */
.inline-block {
    display: inline-block;
    /* - Идет в строку как inline
       - НО можно задавать размеры как block
       - Примеры: img, button, input */
}

/* Скрыть элемент */
.hidden {
    display: none;  /* полностью убирает из потока */
}
```

**Overflow - управление переполнением:**

```css
.container {
    width: 200px;
    height: 100px;
    
    /* Варианты overflow */
    overflow: visible;  /* показать всё (по умолчанию) */
    overflow: hidden;   /* обрезать лишнее */
    overflow: scroll;   /* всегда показывать полосы прокрутки */
    overflow: auto;     /* полосы прокрутки при необходимости */
    
    /* Отдельно для осей */
    overflow-x: auto;   /* горизонтальная прокрутка */
    overflow-y: hidden; /* вертикально обрезать */
}
```

### Практика (10 минут)

Создайте файл `box-model.html` в папке day-12:

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Box Model - Демонстрация</title>
    <style>
        /* Сброс стилей и базовые настройки */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box; /* Важно! */
        }

        body {
            font-family: Arial, sans-serif;
            padding: 20px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            padding: 30px;
            border-radius: 10px;
        }

        h1 {
            text-align: center;
            color: #333;
            margin-bottom: 30px;
        }

        /* Демонстрация Box Model */
        .box-model-demo {
            margin-bottom: 40px;
        }

        .box {
            background: #4CAF50;
            color: white;
            padding: 20px;
            border: 5px solid #2E7D32;
            margin: 20px;
            width: 300px;
            height: 150px;
            position: relative;
        }

        .box-label {
            position: absolute;
            background: rgba(0,0,0,0.7);
            color: white;
            padding: 2px 8px;
            font-size: 12px;
            border-radius: 3px;
        }

        .content-label { top: 50%; left: 50%; transform: translate(-50%, -50%); }
        .padding-label { top: 5px; left: 5px; }
        .border-label { top: -25px; left: -5px; }
        .margin-label { top: -25px; right: -5px; }

        /* Сравнение box-sizing */
        .box-sizing-demo {
            display: flex;
            gap: 30px;
            margin-bottom: 40px;
            flex-wrap: wrap;
        }

        .box-comparison {
            flex: 1;
            min-width: 250px;
        }

        .content-box {
            box-sizing: content-box;
            width: 200px;
            padding: 20px;
            border: 10px solid #FF5722;
            background: #FFCCBC;
            margin-bottom: 10px;
        }

        .border-box {
            box-sizing: border-box;
            width: 200px;
            padding: 20px;
            border: 10px solid #2196F3;
            background: #BBDEFB;
            margin-bottom: 10px;
        }

        .actual-size {
            font-size: 14px;
            color: #666;
            margin-top: 5px;
        }

        /* Display типы */
        .display-demo {
            margin-bottom: 40px;
        }

        .display-container {
            background: #f5f5f5;
            padding: 20px;
            border: 2px dashed #999;
            margin-bottom: 20px;
        }

        .block-element {
            display: block;
            background: #9C27B0;
            color: white;
            padding: 10px;
            margin: 5px 0;
        }

        .inline-element {
            display: inline;
            background: #FF9800;
            color: white;
            padding: 10px;
            margin: 10px;
            /* Заметьте: vertical margin/padding работают странно! */
        }

        .inline-block-element {
            display: inline-block;
            background: #00BCD4;
            color: white;
            padding: 10px;
            margin: 10px;
            width: 150px;
            height: 80px;
        }

        /* Центрирование */
        .centering-demo {
            margin-bottom: 40px;
        }

        .centered-box {
            width: 400px;
            margin: 0 auto; /* Магия центрирования! */
            padding: 20px;
            background: #FFC107;
            text-align: center;
            border-radius: 10px;
        }

        /* Overflow демонстрация */
        .overflow-demo {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 40px;
        }

        .overflow-box {
            width: 200px;
            height: 100px;
            border: 2px solid #333;
            padding: 10px;
            background: #E1F5FE;
        }

        .overflow-visible { overflow: visible; background: #FFEBEE; }
        .overflow-hidden { overflow: hidden; background: #F3E5F5; }
        .overflow-scroll { overflow: scroll; background: #E8F5E9; }
        .overflow-auto { overflow: auto; background: #FFF3E0; }

        /* Схлопывание margin */
        .margin-collapse-demo {
            background: #f9f9f9;
            padding: 20px;
            border: 2px solid #ddd;
        }

        .margin-box {
            background: #3F51B5;
            color: white;
            padding: 20px;
        }

        .margin-top-30 { margin-top: 30px; }
        .margin-bottom-20 { margin-bottom: 20px; }

        /* Responsive размеры */
        .responsive-demo {
            margin-bottom: 40px;
        }

        .responsive-box {
            background: linear-gradient(45deg, #FF6B6B, #4ECDC4);
            color: white;
            padding: 20px;
            margin-bottom: 20px;
            border-radius: 10px;
        }

        .fixed-size {
            width: 300px;
            height: 100px;
        }

        .percentage-size {
            width: 50%;
            height: 100px;
        }

        .viewport-size {
            width: 80vw;
            max-width: 600px;
            height: 20vh;
            min-height: 100px;
        }

        .min-max-size {
            width: 100%;
            max-width: 500px;
            min-width: 200px;
            height: auto;
            min-height: 80px;
        }

        /* Вспомогательные классы */
        .info-text {
            background: #E3F2FD;
            padding: 10px;
            border-left: 4px solid #2196F3;
            margin: 20px 0;
            font-size: 14px;
        }

        code {
            background: #f4f4f4;
            padding: 2px 6px;
            border-radius: 3px;
            font-family: 'Courier New', monospace;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>📦 Box Model и размеры элементов</h1>

        <!-- Box Model визуализация -->
        <section class="box-model-demo">
            <h2>Анатомия Box Model</h2>
            <div class="box">
                <span class="box-label content-label">CONTENT</span>
                <span class="box-label padding-label">padding: 20px</span>
                <span class="box-label border-label">border: 5px</span>
                <span class="box-label margin-label">margin: 20px</span>
                Содержимое элемента
            </div>
            <p class="info-text">
                💡 Каждый элемент = Content + Padding + Border + Margin
            </p>
        </section>

        <!-- Box-sizing сравнение -->
        <section class="box-sizing-demo">
            <div class="box-comparison">
                <h3>content-box (старый способ)</h3>
                <div class="content-box">
                    width: 200px<br>
                    padding: 20px<br>
                    border: 10px
                </div>
                <p class="actual-size">
                    Реальная ширина = 200 + 40 + 20 = <strong>260px</strong>
                </p>
            </div>

            <div class="box-comparison">
                <h3>border-box (современный)</h3>
                <div class="border-box">
                    width: 200px<br>
                    padding: 20px<br>
                    border: 10px
                </div>
                <p class="actual-size">
                    Реальная ширина = <strong>200px</strong> (всё включено!)
                </p>
            </div>
        </section>

        <!-- Display типы -->
        <section class="display-demo">
            <h2>Типы отображения (display)</h2>
            
            <div class="display-container">
                <h3>Block элементы:</h3>
                <div class="block-element">Я блочный элемент 1</div>
                <div class="block-element">Я блочный элемент 2</div>
                <p class="info-text">Занимают всю ширину, каждый с новой строки</p>
            </div>

            <div class="display-container">
                <h3>Inline элементы:</h3>
                <span class="inline-element">Inline 1</span>
                <span class="inline-element">Inline 2</span>
                <span class="inline-element">Inline 3</span>
                <p class="info-text">Идут в строку, размеры задать нельзя</p>
            </div>

            <div class="display-container">
                <h3>Inline-block элементы:</h3>
                <div class="inline-block-element">Inline-block 1</div>
                <div class="inline-block-element">Inline-block 2</div>
                <p class="info-text">В строку, но с возможностью задать размеры</p>
            </div>
        </section>

        <!-- Центрирование -->
        <section class="centering-demo">
            <h2>Центрирование блока</h2>
            <div class="centered-box">
                Я центрирован с помощью<br>
                <code>margin: 0 auto;</code>
            </div>
        </section>

        <!-- Overflow -->
        <section class="overflow-demo">
            <h2>Управление переполнением (overflow)</h2>
            
            <div>
                <h4>visible (по умолчанию)</h4>
                <div class="overflow-box overflow-visible">
                    Этот текст очень длинный и не помещается в контейнер, 
                    но он всё равно отображается полностью, выходя за границы.
                </div>
            </div>

            <div>
                <h4>hidden</h4>
                <div class="overflow-box overflow-hidden">
                    Этот текст очень длинный и не помещается в контейнер, 
                    поэтому лишняя часть обрезается и не видна пользователю.
                </div>
            </div>

            <div>
                <h4>scroll</h4>
                <div class="overflow-box overflow-scroll">
                    Этот текст очень длинный и не помещается в контейнер, 
                    но появляются полосы прокрутки, чтобы увидеть всё.
                </div>
            </div>

            <div>
                <h4>auto</h4>
                <div class="overflow-box overflow-auto">
                    Этот текст очень длинный и не помещается в контейнер, 
                    полосы прокрутки появятся только при необходимости.
                </div>
            </div>
        </section>

        <!-- Схлопывание margin -->
        <section>
            <h2>Схлопывание margin</h2>
            <div class="margin-collapse-demo">
                <div class="margin-box margin-bottom-20">
                    margin-bottom: 20px
                </div>
                <div class="margin-box margin-top-30">
                    margin-top: 30px
                </div>
                <p class="info-text">
                    ⚠️ Расстояние между блоками = 30px (максимальный), а не 50px!
                </p>
            </div>
        </section>

        <!-- Responsive размеры -->
        <section class="responsive-demo">
            <h2>Адаптивные размеры</h2>
            
            <div class="responsive-box fixed-size">
                <strong>Фиксированный:</strong> width: 300px; height: 100px;
            </div>

            <div class="responsive-box percentage-size">
                <strong>Процентный:</strong> width: 50%; height: 100px;
            </div>

            <div class="responsive-box viewport-size">
                <strong>Viewport units:</strong> width: 80vw; height: 20vh;
                <br>С ограничениями: max-width: 600px; min-height: 100px;
            </div>

            <div class="responsive-box min-max-size">
                <strong>Min/Max:</strong> width: 100%; max-width: 500px; min-width: 200px;
            </div>
        </section>
    </div>
</body>
</html>
```

**Задания:**

1. Откройте файл через Live Server
2. В DevTools выберите элемент с классом `.box` и изучите вкладку "Computed"
3. Измените `box-sizing` у `.content-box` на `border-box` и наоборот
4. Попробуйте изменить `display: block` на `display: inline` у блочных элементов
5. Измените размер окна браузера и посмотрите, как ведут себя адаптивные блоки
6. Добавьте отрицательный margin к любому элементу и посмотрите результат

### Ключевые моменты

- Всегда используйте `box-sizing: border-box` для предсказуемых размеров
- Margin схлопываются только по вертикали, не по горизонтали
- `margin: 0 auto` центрирует блочный элемент с заданной шириной
- Inline элементы игнорируют width/height и vertical padding/margin
- Используйте min/max размеры для адаптивности
- Overflow: auto лучше чем scroll для большинства случаев
- Padding в процентах всегда считается от ширины родителя (даже vertical!)

## 🔗 Дополнительные материалы

- [ ] [MDN: Блоковая модель](https://developer.mozilla.org/ru/docs/Learn/CSS/Building_blocks/The_box_model)
- [ ] [CSS Tricks: Box Model](https://css-tricks.com/the-css-box-model/)
- [ ] [Интерактивная демонстрация Box Model](https://codepen.io/carolineartz/full/ogVXZj)
- [ ] [Подробно о схлопывании margin](https://www.joshwcomeau.com/css/rules-of-margin-collapse/)
- [ ] [Box-sizing: border-box FTW](https://www.paulirish.com/2012/box-sizing-border-box-ftw/)

## ✅ Проверь себя

1. Из каких четырех частей состоит Box Model?
2. В чем разница между padding и margin?
3. Как центрировать блочный элемент по горизонтали?
4. Что делает `box-sizing: border-box`?
5. Почему вертикальные margin схлопываются?
6. В чем разница между `display: none` и `visibility: hidden`?

## 🏆 Домашнее задание (опционально)

Создайте страницу-галерею с карточками товаров:

1. Используйте `box-sizing: border-box` для всех элементов
2. Каждая карточка должна иметь:
    - Фиксированную ширину, но адаптивную высоту
    - Padding для внутренних отступов
    - Border и border-radius для красоты
    - Margin для расстояния между карточками
3. Сделайте заголовки карточек с `overflow: hidden` и `text-overflow: ellipsis`
4. Центрируйте контейнер с карточками на странице
5. Добавьте hover-эффект, увеличивающий тень (box-shadow) при наведении