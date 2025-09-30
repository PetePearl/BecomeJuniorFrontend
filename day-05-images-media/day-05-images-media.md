# 📚 Урок 5: Изображения и мультимедиа

## 🎯 Что изучаем сегодня
Визуальный контент делает сайты живыми и привлекательными! Сегодня вы научитесь правильно работать с изображениями, видео и аудио. Узнаете о форматах файлов, оптимизации для веба и доступности. После этого урока вы сможете создавать визуально богатые страницы, которые быстро загружаются и хорошо выглядят на любых устройствах. Это критически важный навык - ведь пользователи принимают решение о сайте за первые 3 секунды!

## 📋 План урока
- **Время:** 25-30 минут
- **Уровень:** Начальный
- **Необходимые знания:** Основы HTML, работа с файлами

## 💡 Основная часть

### Теория (15 минут)

**Базовый тег изображения:**
```html
<img src="путь/к/изображению.jpg" alt="Описание изображения">
```

**Атрибуты изображений:**
```html
<img src="photo.jpg" 
     alt="Описание для скринридеров и SEO"
     width="600" 
     height="400"
     title="Подсказка при наведении"
     loading="lazy">  <!-- Ленивая загрузка -->
```

**Форматы изображений:**
- **JPEG/JPG** - фотографии, много цветов (сжатие с потерями)
- **PNG** - логотипы, прозрачность, скриншоты (без потерь)
- **GIF** - простая анимация, мало цветов
- **WebP** - современный формат, лучшее сжатие
- **SVG** - векторная графика, иконки, логотипы

**Адаптивные изображения:**
```html
<!-- Разные размеры для разных экранов -->
<img src="small.jpg"
     srcset="small.jpg 480w,
             medium.jpg 800w,
             large.jpg 1200w"
     sizes="(max-width: 600px) 480px,
            (max-width: 900px) 800px,
            1200px"
     alt="Адаптивное изображение">

<!-- Picture для разных форматов -->
<picture>
    <source srcset="image.webp" type="image/webp">
    <source srcset="image.jpg" type="image/jpeg">
    <img src="image.jpg" alt="Изображение с fallback">
</picture>
```

**Figure и подписи:**
```html
<figure>
    <img src="diagram.png" alt="График продаж">
    <figcaption>Рис. 1: Продажи за 2024 год</figcaption>
</figure>
```

**Видео:**
```html
<video controls width="600" poster="preview.jpg">
    <source src="video.mp4" type="video/mp4">
    <source src="video.webm" type="video/webm">
    Ваш браузер не поддерживает видео.
</video>

<!-- Атрибуты видео -->
<video controls      <!-- Показать контролы -->
       autoplay      <!-- Автовоспроизведение -->
       muted         <!-- Без звука (нужно для autoplay) -->
       loop          <!-- Зациклить -->
       preload="auto"> <!-- Предзагрузка -->
</video>
```

**Аудио:**
```html
<audio controls>
    <source src="audio.mp3" type="audio/mpeg">
    <source src="audio.ogg" type="audio/ogg">
    Ваш браузер не поддерживает аудио.
</audio>
```

**YouTube и другие embed:**
```html
<!-- YouTube видео -->
<iframe width="560" height="315" 
        src="https://www.youtube.com/embed/VIDEO_ID" 
        frameborder="0" 
        allowfullscreen>
</iframe>

<!-- Google Maps -->
<iframe src="https://maps.google.com/maps?..." 
        width="600" 
        height="450">
</iframe>
```

### Практика (10 минут)

Создайте файл `media.html`:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Галерея и медиа</title>
</head>
<body>
    <header>
        <h1>Моя медиа-галерея</h1>
    </header>

    <main>
        <section>
            <h2>Фотографии</h2>
            
            <!-- Простое изображение -->
            <img src="https://dummyimage.com/300x200" 
                 alt="Заглушка изображения"
                 width="300"
                 height="200">
            
            <!-- Изображение с подписью -->
            <figure>
                <img src="https://dummyimage.com/300x200/88c99a" 
                     alt="Зеленая заглушка"
                     loading="lazy">
                <figcaption>Пример изображения с подписью</figcaption>
            </figure>
        </section>

        <section>
            <h2>Видео</h2>
            
            <!-- Локальное видео -->
            <video controls width="400" poster="https://dummyimage.com/400x225">
                <source src="video.mp4" type="video/mp4">
                Ваш браузер не поддерживает HTML5 видео.
            </video>
            
            <!-- YouTube -->
            <h3>Видео с YouTube</h3>
            <iframe width="400" 
                    height="225" 
                    src="https://www.youtube.com/embed/dQw4w9WgXcQ" 
                    allowfullscreen>
            </iframe>
        </section>

        <section>
            <h2>Адаптивное изображение</h2>
            <picture>
                <source media="(max-width: 600px)" 
                        srcset="https://dummyimage.com/300x200">
                <source media="(max-width: 900px)" 
                        srcset="https://dummyimage.com/600x400">
                <img src="https://dummyimage.com/900x600" 
                     alt="Адаптивное изображение">
            </picture>
        </section>
    </main>
</body>
</html>
```

### Ключевые моменты
- Всегда указывайте `alt` для изображений - это важно для SEO и доступности
- Используйте `loading="lazy"` для изображений вне видимой области
- Оптимизируйте изображения перед загрузкой (размер файла)
- WebP даёт лучшее сжатие, но нужен fallback для старых браузеров
- Для видео всегда предоставляйте несколько форматов

## 🔗 Дополнительные материалы
- [ ] [MDN: Изображения в HTML](https://developer.mozilla.org/ru/docs/Learn/HTML/Multimedia_and_embedding/Images_in_HTML)
- [ ] [Оптимизация изображений для веба](https://web.dev/fast/#optimize-your-images)
- [ ] [Сервис оптимизации изображений](https://tinypng.com/)

## ✅ Проверь себя
1. Почему важен атрибут `alt` у изображений?
2. Какой формат лучше для фотографий, а какой для логотипов?
3. Что делает атрибут `loading="lazy"`?
4. Как сделать видео с автовоспроизведением?

## 🏆 Домашнее задание (опционально)
Создайте страницу-портфолио с:
- Галереей из 6 изображений в сетке
- Хотя бы одним видео (можно YouTube)
- Использованием `figure` и `figcaption`
- Адаптивными изображениями через `picture`
- Правильными `alt` описаниями
- Найти в интернете сервис с `placeholder`-ами изображений и догадаться для чего такие сервисы используют

