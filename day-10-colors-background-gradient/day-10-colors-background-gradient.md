# 📚 Урок 10: Цвета, фоны и градиенты

## 🎯 Что изучаем сегодня

Цвет - это эмоция вашего сайта! Сегодня вы научитесь работать с цветами в CSS, создавать красивые фоны и современные градиенты. После этого урока ваши страницы перестанут быть черно-белыми, и вы сможете создавать визуально привлекательные дизайны. Это один из самых творческих уроков - вы узнаете, как профессионалы делают сайты красивыми и запоминающимися!

## 📋 План урока

- **Время:** 25-30 минут
- **Уровень:** Начальный
- **Необходимые знания:** Уроки 8-9 (основы CSS, селекторы)

## 📖 Термины урока

- **RGB (Red, Green, Blue)** - способ задания цвета через комбинацию красного, зеленого и синего (как смешивание красок)
- **HEX (Hexadecimal)** - шестнадцатеричный код цвета, начинается с # (например, #FF0000 для красного)
- **HSL (Hue, Saturation, Lightness)** - цвет через оттенок, насыщенность и яркость (как настройки в фоторедакторе)
- **Opacity/Alpha-канал** - прозрачность элемента (0 = полностью прозрачный, 1 = непрозрачный)
- **Градиент** - плавный переход от одного цвета к другому (как закат на небе)
- **Background** - фон элемента (может быть цветом, картинкой или градиентом)
- **Foreground** - передний план, обычно цвет текста (color)
- **Контрастность** - разница между светлым и темным (важно для читаемости)
- **Фоновое изображение** - картинка, используемая как фон элемента
- **Линейный градиент** - переход цвета по прямой линии
- **Радиальный градиент** - переход цвета от центра к краям (как круги на воде)

## 💡 Основная часть

### Теория (15-20 минут)

**Способы задания цветов в CSS:**

```css
/* 1. Именованные цвета (140 штук) */
color: red;
color: blue;
color: tomato;
color: cornflowerblue;

/* 2. HEX - шестнадцатеричный код */
color: #FF0000;     /* красный */
color: #00FF00;     /* зеленый */
color: #0000FF;     /* синий */
color: #000000;     /* черный */
color: #FFFFFF;     /* белый */
color: #808080;     /* серый */

/* Сокращенная запись (когда парные символы одинаковые) */
color: #F00;        /* то же, что #FF0000 */
color: #FFF;        /* то же, что #FFFFFF */

/* 3. RGB - через каналы (0-255 для каждого) */
color: rgb(255, 0, 0);      /* красный */
color: rgb(0, 255, 0);      /* зеленый */
color: rgb(0, 0, 255);      /* синий */
color: rgb(128, 128, 128);  /* серый */

/* 4. RGBA - RGB с прозрачностью */
color: rgba(255, 0, 0, 0.5);   /* полупрозрачный красный */
color: rgba(0, 0, 0, 0.8);     /* почти непрозрачный черный */
color: rgba(255, 255, 255, 0); /* полностью прозрачный белый */

/* 5. HSL - оттенок, насыщенность, яркость */
color: hsl(0, 100%, 50%);      /* красный */
color: hsl(120, 100%, 50%);    /* зеленый */
color: hsl(240, 100%, 50%);    /* синий */
color: hsl(0, 0%, 50%);        /* серый */

/* 6. HSLA - HSL с прозрачностью */
color: hsla(0, 100%, 50%, 0.5); /* полупрозрачный красный */
```

**Как понимать эти форматы:**

- **HEX**: #RRGGBB - по 2 символа на каждый цвет
    
    - FF = максимум (255)
    - 00 = минимум (0)
    - #FF0000 = максимум красного, ноль зеленого и синего
- **RGB**: Представьте три лампочки (красная, зеленая, синяя)
    
    - rgb(255, 0, 0) = красная на максимум, остальные выключены
    - rgb(255, 255, 0) = красная + зеленая = желтый
    - rgb(255, 255, 255) = все на максимум = белый
- **HSL**: Как выбор цвета в графическом редакторе
    
    - Hue (0-360°) = цвет на цветовом круге
    - Saturation (0-100%) = насыщенность (0% = серый)
    - Lightness (0-100%) = яркость (0% = черный, 100% = белый)

**Работа с фонами:**

```css
/* Простой цветной фон */
.element {
    background-color: lightblue;
}

/* Фоновое изображение */
.element {
    background-image: url('image.jpg');
    background-repeat: no-repeat;      /* не повторять */
    background-position: center;        /* позиция по центру */
    background-size: cover;            /* заполнить весь элемент */
}

/* Сокращенная запись */
.element {
    background: lightblue url('image.jpg') no-repeat center/cover;
}

/* Множественные фоны (слоями) */
.element {
    background: 
        url('stars.png') top left no-repeat,
        url('moon.png') top right no-repeat,
        linear-gradient(to bottom, #001, #003);
}
```

**Параметры background:**

```css
/* background-repeat - как повторяется фон */
background-repeat: repeat;      /* повторять (по умолчанию) */
background-repeat: repeat-x;    /* только по горизонтали */
background-repeat: repeat-y;    /* только по вертикали */
background-repeat: no-repeat;   /* не повторять */
background-repeat: space;       /* с равными промежутками */
background-repeat: round;       /* растянуть до целого числа */

/* background-position - позиция фона */
background-position: top left;
background-position: center;
background-position: bottom right;
background-position: 50% 50%;      /* в процентах */
background-position: 10px 20px;    /* в пикселях */

/* background-size - размер фона */
background-size: auto;         /* исходный размер */
background-size: cover;        /* заполнить весь элемент */
background-size: contain;      /* вписать целиком */
background-size: 100% 100%;    /* растянуть */
background-size: 200px 150px;  /* конкретные размеры */

/* background-attachment - прокрутка фона */
background-attachment: scroll;  /* прокручивается с контентом */
background-attachment: fixed;   /* фиксирован относительно окна */
background-attachment: local;   /* прокручивается с содержимым */
```

**Градиенты - плавные переходы цветов:**

```css
/* Линейный градиент (по прямой) */
.gradient1 {
    background: linear-gradient(to right, red, yellow);
}

.gradient2 {
    background: linear-gradient(45deg, blue, green);
}

.gradient3 {
    background: linear-gradient(
        to bottom,
        red 0%,
        yellow 50%,
        green 100%
    );
}

/* Множественные точки */
.rainbow {
    background: linear-gradient(
        to right,
        red,
        orange,
        yellow,
        green,
        blue,
        indigo,
        violet
    );
}

/* Резкие переходы */
.stripes {
    background: linear-gradient(
        to right,
        blue 25%,
        white 25% 50%,
        blue 50% 75%,
        white 75%
    );
}

/* Радиальный градиент (от центра) */
.radial1 {
    background: radial-gradient(circle, yellow, orange);
}

.radial2 {
    background: radial-gradient(
        circle at top left,
        white,
        lightblue
    );
}

/* Конический градиент (по кругу) */
.conic {
    background: conic-gradient(
        from 0deg,
        red,
        yellow,
        green,
        blue,
        red
    );
}

/* Повторяющиеся градиенты */
.repeating {
    background: repeating-linear-gradient(
        45deg,
        yellow 0px,
        yellow 10px,
        black 10px,
        black 20px
    );
}
```

**Прозрачность и смешивание:**

```css
/* opacity - прозрачность всего элемента */
.transparent {
    opacity: 0.5;  /* 50% прозрачность */
}

/* Только прозрачный фон */
.transparent-bg {
    background-color: rgba(255, 255, 255, 0.8);
}

/* mix-blend-mode - режимы смешивания */
.blend {
    mix-blend-mode: multiply;    /* умножение */
    mix-blend-mode: screen;      /* экран */
    mix-blend-mode: overlay;     /* перекрытие */
}
```

### Практика (10 минут)

Создайте файл `colors-backgrounds.html` в папке day-10:

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Цвета и градиенты</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 20px;
            /* Градиентный фон всей страницы */
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        /* Карточки с разными типами фонов */
        .card {
            background: white;
            border-radius: 10px;
            padding: 20px;
            margin: 20px 0;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        /* Примеры цветов */
        .color-palette {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }

        .color-box {
            width: 100px;
            height: 100px;
            border-radius: 5px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 12px;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.5);
        }

        .color1 { background-color: #FF6B6B; }
        .color2 { background-color: rgb(79, 172, 254); }
        .color3 { background-color: hsl(150, 70%, 50%); }
        .color4 { background-color: rgba(255, 193, 7, 0.8); }

        /* Градиенты */
        .gradient-examples {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin: 20px 0;
        }

        .gradient-box {
            height: 150px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        .gradient1 {
            background: linear-gradient(to right, #f093fb, #f5576c);
        }

        .gradient2 {
            background: linear-gradient(135deg, #667eea, #764ba2);
        }

        .gradient3 {
            background: radial-gradient(circle, #ffeaa7, #fdcb6e);
        }

        .gradient4 {
            background: conic-gradient(from 180deg, #ff6b6b, #4ecdc4, #ffe66d, #ff6b6b);
        }

        .gradient5 {
            background: repeating-linear-gradient(
                45deg,
                #606dbc,
                #606dbc 10px,
                #465298 10px,
                #465298 20px
            );
        }

        .gradient6 {
            background: 
                linear-gradient(217deg, rgba(255,0,0,.8), rgba(255,0,0,0) 70%),
                linear-gradient(127deg, rgba(0,255,0,.8), rgba(0,255,0,0) 70%),
                linear-gradient(336deg, rgba(0,0,255,.8), rgba(0,0,255,0) 70%);
        }

        /* Фоновое изображение с наложением */
        .image-overlay {
            height: 300px;
            background: 
                linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.7)),
                url('https://picsum.photos/800/300') center/cover;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 24px;
            border-radius: 10px;
            margin: 20px 0;
        }

        /* Анимированный градиент */
        .animated-gradient {
            background: linear-gradient(-45deg, #ee7752, #e73c7e, #23a6d5, #23d5ab);
            background-size: 400% 400%;
            animation: gradient-animation 10s ease infinite;
            height: 100px;
            border-radius: 10px;
            margin: 20px 0;
        }

        @keyframes gradient-animation {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        /* Прозрачность */
        .transparency-demo {
            position: relative;
            padding: 20px;
            background: url('https://picsum.photos/400/200') center/cover;
            border-radius: 10px;
        }

        .transparent-overlay {
            background: rgba(255, 255, 255, 0.9);
            padding: 20px;
            border-radius: 5px;
        }

        /* Текст с градиентом */
        .gradient-text {
            font-size: 48px;
            font-weight: bold;
            background: linear-gradient(to right, #f093fb, #f5576c);
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
            text-align: center;
            margin: 30px 0;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="card">
            <h1 class="gradient-text">Цвета и Градиенты в CSS</h1>
        </div>

        <div class="card">
            <h2>Способы задания цветов</h2>
            <div class="color-palette">
                <div class="color-box color1">HEX<br>#FF6B6B</div>
                <div class="color-box color2">RGB<br>rgb(79, 172, 254)</div>
                <div class="color-box color3">HSL<br>hsl(150, 70%, 50%)</div>
                <div class="color-box color4">RGBA<br>rgba(255, 193, 7, 0.8)</div>
            </div>
        </div>

        <div class="card">
            <h2>Примеры градиентов</h2>
            <div class="gradient-examples">
                <div class="gradient-box gradient1">Линейный</div>
                <div class="gradient-box gradient2">Диагональный</div>
                <div class="gradient-box gradient3">Радиальный</div>
                <div class="gradient-box gradient4">Конический</div>
                <div class="gradient-box gradient5">Полоски</div>
                <div class="gradient-box gradient6">Множественный</div>
            </div>
        </div>

        <div class="card">
            <h2>Фоновое изображение с наложением</h2>
            <div class="image-overlay">
                <h3>Текст поверх изображения</h3>
            </div>
        </div>

        <div class="card">
            <h2>Анимированный градиент</h2>
            <div class="animated-gradient"></div>
        </div>

        <div class="card">
            <h2>Прозрачность и наложение</h2>
            <div class="transparency-demo">
                <div class="transparent-overlay">
                    <p>Этот блок имеет полупрозрачный белый фон, через который видно изображение позади.</p>
                </div>
            </div>
        </div>
    </div>
</body>
</html>
```

**Задания:**

1. Сохраните файл и откройте через Live Server
2. В DevTools измените цвета в градиентах
3. Попробуйте изменить направление градиентов (to left, to top, 90deg)
4. Измените прозрачность у rgba цветов
5. Добавьте свой градиент с 5 цветами
6. Поэкспериментируйте с background-size у анимированного градиента

### Ключевые моменты

- HEX удобен для копирования из дизайн-макетов (#FF0000)
- RGB интуитивен для программистов rgb(255, 0, 0)
- HSL лучше для создания цветовых схем hsl(0, 100%, 50%)
- RGBA/HSLA для прозрачности без влияния на дочерние элементы
- Градиенты могут заменить изображения и уменьшить размер страницы
- background-size: cover растягивает изображение на весь контейнер
- Всегда проверяйте контрастность текста на фоне для читаемости

## 🔗 Дополнительные материалы

- [ ] [MDN: Работа с цветами в CSS](https://developer.mozilla.org/ru/docs/Web/CSS/CSS_Colors/Applying_color)
- [ ] [CSS Gradient Generator](https://cssgradient.io/)
- [ ] [Coolors - генератор цветовых палитр](https://coolors.co/)
- [ ] [WebAIM: Проверка контрастности](https://webaim.org/resources/contrastchecker/)
- [ ] [CSS Tricks: Полное руководство по градиентам](https://css-tricks.com/a-complete-guide-to-css-gradients/)
- [ ] [Unsplash - бесплатные изображения для фонов](https://unsplash.com/)

## ✅ Проверь себя

1. В чем разница между opacity и rgba для прозрачности?
2. Как сделать градиент под углом 45 градусов?
3. Что делает background-size: cover?
4. Как создать повторяющиеся полоски с градиентом?
5. Можно ли использовать несколько фоновых изображений?

## 🏆 Домашнее задание (опционально)

Создайте страницу-визитку с использованием:

1. Градиентный фон для всей страницы
2. Карточки с разными типами градиентов
3. Текст с градиентным заполнением
4. Секция с фоновым изображением и полупрозрачным наложением
5. Кнопки, меняющие градиент при наведении
6. Минимум 3 разных способа задания цветов (HEX, RGB, HSL)

Проверьте контрастность текста на всех фонах через WebAIM (ссылка выше).