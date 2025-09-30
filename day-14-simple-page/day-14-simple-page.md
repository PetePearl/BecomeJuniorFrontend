# 📚 Урок 14: Практика: создание простой страницы

## 🎯 Что изучаем сегодня

Время применить все знания на практике! Сегодня мы создадим полноценную веб-страницу с нуля, используя все изученные концепции: HTML-структуру, текстовые элементы, изображения, ссылки, формы и CSS-стилизацию. После этого урока у вас будет готовый проект в портфолио - страница кафе, которую можно показать как пример вашей работы!

## 📋 План урока

- **Время:** 45-60 минут
- **Уровень:** Начальный
- **Необходимые знания:** Уроки 1-13 (HTML основы, CSS основы, позиционирование)

## 📖 Термины урока

- **Проект** - законченная работа, объединяющая несколько технологий
- **Макет (Layout)** - структура расположения элементов на странице
- **Секция** - логическая часть страницы (шапка, о нас, меню, контакты)
- **Навигация** - система ссылок для перемещения по сайту
- **Hero-секция** - большая привлекательная секция в начале страницы
- **Call-to-action (CTA)** - призыв к действию (кнопка "Заказать", "Позвонить")
- **Responsive** - адаптивность, хорошее отображение на разных устройствах
- **Hover-эффекты** - изменения при наведении мыши
- **Файловая структура** - организация файлов проекта в папки

## 💡 Основная часть

### Теория (5 минут)

**Что мы будем создавать:** Одностраничный сайт для вымышленного кафе "Coffee House" с секциями:

- Фиксированная навигация
- Hero-секция с призывом к действию
- Секция "О нас"
- Меню с карточками блюд
- Форма бронирования
- Контакты и карта
- Футер с социальными сетями

**Структура проекта:**

```
cafe-project/
├── index.html
├── styles.css
└── images/
    ├── hero-bg.jpg
    ├── coffee-1.jpg
    ├── coffee-2.jpg
    └── coffee-3.jpg
```

### Практика (40-50 минут)

**Шаг 1: Создайте структуру проекта**

Создайте папку `cafe-project` в папке `day-14` и файлы внутри.

**Шаг 2: HTML структура**

Создайте файл `index.html`:

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Coffee House - Уютное кафе в центре города</title>
    <meta name="description" content="Coffee House - лучший кофе в городе. Уютная атмосфера, свежая выпечка и ароматный кофе ждут вас!">
    
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Open+Sans:wght@400;600&display=swap" rel="stylesheet">
    
    <!-- Наши стили -->
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <!-- Навигация -->
    <nav class="navbar">
        <div class="container">
            <div class="nav-brand">Coffee House</div>
            <ul class="nav-menu">
                <li><a href="#home">Главная</a></li>
                <li><a href="#about">О нас</a></li>
                <li><a href="#menu">Меню</a></li>
                <li><a href="#booking">Бронирование</a></li>
                <li><a href="#contacts">Контакты</a></li>
            </ul>
        </div>
    </nav>

    <!-- Hero секция -->
    <section id="home" class="hero">
        <div class="hero-content">
            <h1 class="hero-title">Добро пожаловать в Coffee House</h1>
            <p class="hero-subtitle">Место, где кофе становится искусством</p>
            <a href="#menu" class="btn btn-primary">Посмотреть меню</a>
        </div>
    </section>

    <!-- О нас -->
    <section id="about" class="about">
        <div class="container">
            <h2 class="section-title">О нашем кафе</h2>
            <div class="about-content">
                <div class="about-text">
                    <p>Coffee House - это не просто кафе, это место, где каждая чашка кофе рассказывает свою историю. Мы открылись в 2020 году с простой миссией: делать лучший кофе в городе.</p>
                    <p>Наши бариста - настоящие профессионалы своего дела, которые знают все тонкости приготовления идеального эспрессо, капучино или латте. Мы используем только отборные зерна арабики из лучших регионов мира.</p>
                    <ul class="features-list">
                        <li>✓ Свежеобжаренный кофе каждый день</li>
                        <li>✓ Уютная атмосфера для работы и отдыха</li>
                        <li>✓ Бесплатный Wi-Fi</li>
                        <li>✓ Веганские и безглютеновые опции</li>
                    </ul>
                </div>
                <div class="about-image">
                    <img src="https://picsum.photos/500/400?random=1" alt="Интерьер кафе">
                </div>
            </div>
        </div>
    </section>

    <!-- Меню -->
    <section id="menu" class="menu">
        <div class="container">
            <h2 class="section-title">Наше меню</h2>
            <p class="section-subtitle">Выберите свой идеальный напиток</p>
            
            <div class="menu-grid">
                <!-- Карточка 1 -->
                <div class="menu-card">
                    <img src="https://picsum.photos/300/200?random=2" alt="Эспрессо" class="menu-image">
                    <div class="menu-content">
                        <h3 class="menu-title">Эспрессо</h3>
                        <p class="menu-description">Классический итальянский эспрессо с насыщенным вкусом</p>
                        <div class="menu-footer">
                            <span class="menu-price">120 ₽</span>
                            <button class="btn-small">Заказать</button>
                        </div>
                    </div>
                </div>

                <!-- Карточка 2 -->
                <div class="menu-card">
                    <img src="https://picsum.photos/300/200?random=3" alt="Капучино" class="menu-image">
                    <div class="menu-content">
                        <h3 class="menu-title">Капучино</h3>
                        <p class="menu-description">Эспрессо с молочной пенкой и нежным вкусом</p>
                        <div class="menu-footer">
                            <span class="menu-price">180 ₽</span>
                            <button class="btn-small">Заказать</button>
                        </div>
                    </div>
                </div>

                <!-- Карточка 3 -->
                <div class="menu-card">
                    <img src="https://picsum.photos/300/200?random=4" alt="Латте" class="menu-image">
                    <div class="menu-content">
                        <h3 class="menu-title">Латте</h3>
                        <p class="menu-description">Мягкий кофейный напиток с большим количеством молока</p>
                        <div class="menu-footer">
                            <span class="menu-price">200 ₽</span>
                            <button class="btn-small">Заказать</button>
                        </div>
                    </div>
                </div>

                <!-- Карточка 4 -->
                <div class="menu-card">
                    <img src="https://picsum.photos/300/200?random=5" alt="Раф" class="menu-image">
                    <div class="menu-content">
                        <h3 class="menu-title">Раф кофе</h3>
                        <p class="menu-description">Нежный кофейный напиток со сливками и ванилью</p>
                        <div class="menu-footer">
                            <span class="menu-price">220 ₽</span>
                            <button class="btn-small">Заказать</button>
                        </div>
                    </div>
                </div>

                <!-- Карточка 5 -->
                <div class="menu-card">
                    <img src="https://picsum.photos/300/200?random=6" alt="Американо" class="menu-image">
                    <div class="menu-content">
                        <h3 class="menu-title">Американо</h3>
                        <p class="menu-description">Эспрессо, разбавленный горячей водой</p>
                        <div class="menu-footer">
                            <span class="menu-price">150 ₽</span>
                            <button class="btn-small">Заказать</button>
                        </div>
                    </div>
                </div>

                <!-- Карточка 6 -->
                <div class="menu-card">
                    <img src="https://picsum.photos/300/200?random=7" alt="Флэт Уайт" class="menu-image">
                    <div class="menu-content">
                        <h3 class="menu-title">Флэт Уайт</h3>
                        <p class="menu-description">Двойной эспрессо с тонким слоем молочной пены</p>
                        <div class="menu-footer">
                            <span class="menu-price">190 ₽</span>
                            <button class="btn-small">Заказать</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Форма бронирования -->
    <section id="booking" class="booking">
        <div class="container">
            <h2 class="section-title">Забронировать столик</h2>
            <p class="section-subtitle">Гарантируйте себе место в нашем уютном кафе</p>
            
            <form class="booking-form">
                <div class="form-row">
                    <div class="form-group">
                        <label for="name">Ваше имя *</label>
                        <input type="text" id="name" name="name" required placeholder="Иван Иванов">
                    </div>
                    <div class="form-group">
                        <label for="phone">Телефон *</label>
                        <input type="tel" id="phone" name="phone" required placeholder="+7 (999) 123-45-67">
                    </div>
                </div>
                
                <div class="form-row">
                    <div class="form-group">
                        <label for="date">Дата *</label>
                        <input type="date" id="date" name="date" required>
                    </div>
                    <div class="form-group">
                        <label for="time">Время *</label>
                        <input type="time" id="time" name="time" required>
                    </div>
                    <div class="form-group">
                        <label for="guests">Количество гостей *</label>
                        <select id="guests" name="guests" required>
                            <option value="">Выберите...</option>
                            <option value="1">1 человек</option>
                            <option value="2">2 человека</option>
                            <option value="3">3 человека</option>
                            <option value="4">4 человека</option>
                            <option value="5+">5+ человек</option>
                        </select>
                    </div>
                </div>
                
                <div class="form-group">
                    <label for="message">Дополнительные пожелания</label>
                    <textarea id="message" name="message" rows="4" placeholder="Например: столик у окна, детский стульчик..."></textarea>
                </div>
                
                <button type="submit" class="btn btn-primary">Забронировать</button>
            </form>
        </div>
    </section>

    <!-- Контакты -->
    <section id="contacts" class="contacts">
        <div class="container">
            <h2 class="section-title">Контакты</h2>
            
            <div class="contacts-grid">
                <div class="contact-info">
                    <div class="contact-item">
                        <h3>📍 Адрес</h3>
                        <p>ул. Примерная, 123<br>Москва, 123456</p>
                    </div>
                    <div class="contact-item">
                        <h3>📞 Телефон</h3>
                        <p><a href="tel:+79991234567">+7 (999) 123-45-67</a></p>
                    </div>
                    <div class="contact-item">
                        <h3>✉️ Email</h3>
                        <p><a href="mailto:info@coffeehouse.ru">info@coffeehouse.ru</a></p>
                    </div>
                    <div class="contact-item">
                        <h3>🕒 Часы работы</h3>
                        <p>Пн-Пт: 08:00 - 22:00<br>
                        Сб-Вс: 09:00 - 23:00</p>
                    </div>
                </div>
                
                <div class="map">
                    <!-- Здесь обычно вставляется карта -->
                    <div class="map-placeholder">
                        <p>Карта</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Футер -->
    <footer class="footer">
        <div class="container">
            <div class="footer-content">
                <div class="footer-brand">
                    <h3>Coffee House</h3>
                    <p>Лучший кофе в городе с 2020 года</p>
                </div>
                
                <div class="footer-links">
                    <h4>Быстрые ссылки</h4>
                    <ul>
                        <li><a href="#about">О нас</a></li>
                        <li><a href="#menu">Меню</a></li>
                        <li><a href="#booking">Бронирование</a></li>
                        <li><a href="#contacts">Контакты</a></li>
                    </ul>
                </div>
                
                <div class="footer-social">
                    <h4>Мы в соцсетях</h4>
                    <div class="social-links">
                        <a href="#" class="social-link">Instagram</a>
                        <a href="#" class="social-link">Facebook</a>
                        <a href="#" class="social-link">VK</a>
                    </div>
                </div>
            </div>
            
            <div class="footer-bottom">
                <p>&copy; 2024 Coffee House. Все права защищены.</p>
            </div>
        </div>
    </footer>
</body>
</html>
```

**Шаг 3: CSS стили**

Создайте файл `styles.css`:

```css
/* Сброс стилей и базовые настройки */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* CSS переменные для цветов */
:root {
    --primary-color: #8B4513;
    --secondary-color: #D2691E;
    --dark-color: #333;
    --light-color: #f8f8f8;
    --text-color: #555;
    --border-radius: 8px;
}

/* Базовые стили */
body {
    font-family: 'Open Sans', Arial, sans-serif;
    line-height: 1.6;
    color: var(--text-color);
}

h1, h2, h3, h4 {
    font-family: 'Playfair Display', Georgia, serif;
    color: var(--dark-color);
    line-height: 1.2;
}

a {
    text-decoration: none;
    color: inherit;
    transition: color 0.3s ease;
}

a:hover {
    color: var(--primary-color);
}

img {
    max-width: 100%;
    height: auto;
    display: block;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

/* Утилиты */
.section-title {
    font-size: 2.5rem;
    text-align: center;
    margin-bottom: 1rem;
    color: var(--dark-color);
}

.section-subtitle {
    text-align: center;
    margin-bottom: 3rem;
    font-size: 1.1rem;
    color: var(--text-color);
}

/* Навигация */
.navbar {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    background: white;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    z-index: 1000;
}

.navbar .container {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 20px;
}

.nav-brand {
    font-family: 'Playfair Display', serif;
    font-size: 1.5rem;
    font-weight: 700;
    color: var(--primary-color);
}

.nav-menu {
    display: flex;
    list-style: none;
    gap: 2rem;
}

.nav-menu a {
    color: var(--dark-color);
    font-weight: 600;
    padding: 0.5rem 0;
    position: relative;
}

.nav-menu a::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0;
    height: 2px;
    background: var(--primary-color);
    transition: width 0.3s ease;
}

.nav-menu a:hover::after {
    width: 100%;
}

/* Hero секция */
.hero {
    margin-top: 60px; /* Высота навигации */
    height: 100vh;
    background: linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.4)),
                url('https://picsum.photos/1920/1080?random=10') center/cover;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: white;
}

.hero-content {
    max-width: 800px;
    padding: 2rem;
}

.hero-title {
    font-size: 3.5rem;
    margin-bottom: 1rem;
    color: white;
}

.hero-subtitle {
    font-size: 1.5rem;
    margin-bottom: 2rem;
    font-weight: 300;
}

/* Кнопки */
.btn {
    display: inline-block;
    padding: 12px 30px;
    border-radius: var(--border-radius);
    font-weight: 600;
    transition: all 0.3s ease;
    cursor: pointer;
    border: none;
}

.btn-primary {
    background: var(--primary-color);
    color: white;
}

.btn-primary:hover {
    background: var(--secondary-color);
    transform: translateY(-2px);
    box-shadow: 0 5px 15px rgba(0,0,0,0.2);
}

.btn-small {
    padding: 8px 20px;
    background: var(--primary-color);
    color: white;
    border: none;
    border-radius: var(--border-radius);
    cursor: pointer;
    transition: all 0.3s ease;
}

.btn-small:hover {
    background: var(--secondary-color);
}

/* О нас */
.about {
    padding: 80px 0;
    background: white;
}

.about-content {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3rem;
    align-items: center;
}

.about-text p {
    margin-bottom: 1.5rem;
}

.features-list {
    list-style: none;
    margin-top: 2rem;
}

.features-list li {
    padding: 0.5rem 0;
    font-size: 1.1rem;
}

.about-image img {
    border-radius: var(--border-radius);
    box-shadow: 0 10px 30px rgba(0,0,0,0.1);
}

/* Меню */
.menu {
    padding: 80px 0;
    background: var(--light-color);
}

.menu-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
}

.menu-card {
    background: white;
    border-radius: var(--border-radius);
    overflow: hidden;
    box-shadow: 0 5px 15px rgba(0,0,0,0.08);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.menu-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 30px rgba(0,0,0,0.15);
}

.menu-image {
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.menu-content {
    padding: 1.5rem;
}

.menu-title {
    font-size: 1.5rem;
    margin-bottom: 0.5rem;
}

.menu-description {
    margin-bottom: 1rem;
    color: var(--text-color);
}

.menu-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.menu-price {
    font-size: 1.25rem;
    font-weight: bold;
    color: var(--primary-color);
}

/* Форма бронирования */
.booking {
    padding: 80px 0;
    background: white;
}

.booking-form {
    max-width: 800px;
    margin: 0 auto;
}

.form-row {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 1.5rem;
    margin-bottom: 1.5rem;
}

.form-group {
    display: flex;
    flex-direction: column;
}

.form-group label {
    margin-bottom: 0.5rem;
    font-weight: 600;
    color: var(--dark-color);
}

.form-group input,
.form-group select,
.form-group textarea {
    padding: 12px;
    border: 1px solid #ddd;
    border-radius: var(--border-radius);
    font-size: 1rem;
    transition: border-color 0.3s ease;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
    outline: none;
    border-color: var(--primary-color);
}

.form-group textarea {
    resize: vertical;
}

.booking-form .btn {
    width: 100%;
    margin-top: 1rem;
}

/* Контакты */
.contacts {
    padding: 80px 0;
    background: var(--light-color);
}

.contacts-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3rem;
}

.contact-info {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
}

.contact-item h3 {
    margin-bottom: 0.5rem;
    color: var(--primary-color);
}

.contact-item p {
    line-height: 1.8;
}

.map-placeholder {
    background: #e0e0e0;
    height: 400px;
    border-radius: var(--border-radius);
    display: flex;
    align-items: center;
    justify-content: center;
    color: #999;
    font-size: 2rem;
}

/* Футер */
.footer {
    background: var(--dark-color);
    color: white;
    padding: 40px 0 20px;
}

.footer-content {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr;
    gap: 2rem;
    margin-bottom: 2rem;
}

.footer-brand h3 {
    color: white;
    margin-bottom: 0.5rem;
}

.footer-links h4,
.footer-social h4 {
    color: white;
    margin-bottom: 1rem;
}

.footer-links ul {
    list-style: none;
}

.footer-links li {
    margin-bottom: 0.5rem;
}

.footer-links a {
    color: #ccc;
}

.footer-links a:hover {
    color: white;
}

.social-links {
    display: flex;
    gap: 1rem;
}

.social-link {
    padding: 8px 15px;
    background: var(--primary-color);
    border-radius: var(--border-radius);
    color: white;
    transition: background 0.3s ease;
}

.social-link:hover {
    background: var(--secondary-color);
    color: white;
}

.footer-bottom {
    border-top: 1px solid #555;
    padding-top: 20px;
    text-align: center;
    color: #999;
}

/* Плавная прокрутка */
html {
    scroll-behavior: smooth;
}

/* Адаптивность */
@media (max-width: 768px) {
    .hero-title {
        font-size: 2rem;
    }
    
    .hero-subtitle {
        font-size: 1.2rem;
    }
    
    .nav-menu {
        flex-direction: column;
        gap: 0.5rem;
    }
    
    .about-content,
    .contacts-grid {
        grid-template-columns: 1fr;
    }
    
    .menu-grid {
        grid-template-columns: 1fr;
    }
    
    .footer-content {
        grid-template-columns: 1fr;
    }
    
    .contact-info {
        grid-template-columns: 1fr;
    }
}
```

**Задания:**

1. Сохраните оба файла и откройте через Live Server
2. Проверьте работу навигации - клики должны плавно прокручивать к секциям
3. Наведите на карточки меню - должны подниматься
4. Заполните форму бронирования и проверьте валидацию
5. Измените цвета через CSS переменные в `:root`
6. Проверьте адаптивность - измените размер окна браузера

### Ключевые моменты

- Используйте семантические HTML теги для структуры
- CSS переменные упрощают изменение цветовой схемы
- Фиксированная навигация требует отступа у следующего элемента
- Grid отлично подходит для карточек и форм
- Всегда добавляйте hover-эффекты для интерактивности
- Плавная прокрутка через `scroll-behavior: smooth`
- Проверяйте адаптивность на разных размерах экрана

## 🔗 Дополнительные материалы

- [ ] [MDN: Создание веб-сайта](https://developer.mozilla.org/ru/docs/Learn/Getting_started_with_the_web)
- [ ] [Примеры лендингов для вдохновения](https://onepagelove.com/)
- [ ] [Бесплатные изображения - Unsplash](https://unsplash.com/)
- [ ] [Генератор цветовых схем](https://coolors.co/)
- [ ] [Google Fonts](https://fonts.google.com/)

## ✅ Проверь себя

1. Все ли секции логично структурированы?
2. Работает ли навигация по якорям?
3. Есть ли hover-эффекты на интерактивных элементах?
4. Корректно ли работает форма?
5. Адаптивна ли страница для мобильных устройств?

## 🏆 Домашнее задание (опционально)

Доработайте созданную страницу:

1. Оптимизируйте изображения (используйте реальные, а не placeholder)
2. Поменяйте стили по своему вкусу
3. Создайте мобильное меню-бургер
4. Добавьте анимацию появления элементов при прокрутке
5. Добавьте модальное окно с детальной информацией о напитках
6. Создайте слайдер с отзывами клиентов
7. Добавьте карту Google Maps или Яндекс.Карты вместо placeholder

**Дополнительные улучшения:**
- Добавьте meta-теги для SEO
- Создайте favicon для сайта
- Добавьте страницу 404

### Рефлексия

После завершения проекта ответьте на вопросы:

1. Какие части было сложнее всего реализовать?
2. Что нового вы узнали в процессе?
3. Как бы вы улучшили структуру кода?
4. Какие еще функции хотели бы добавить?

### Чеклист готового проекта

- [ ] HTML валиден (проверено через W3C Validator)
- [ ] CSS организован и использует переменные
- [ ] Все ссылки работают корректно
- [ ] Изображения имеют alt-атрибуты
- [ ] Форма имеет правильные типы полей
- [ ] Сайт адаптивен на мобильных устройствах
- [ ] Есть hover-эффекты на интерактивных элементах
- [ ] Навигация зафиксирована при прокрутке
- [ ] Код отформатирован и читаем
- [ ] Файлы организованы в правильную структуру

---

_💬 Заметки для себя:_

**Что мы закрепили в этом проекте:**

- HTML структура и семантика (уроки 2-3)
- Работа с текстом и заголовками (урок 3)
- Создание навигации и ссылок (урок 4)
- Использование изображений (урок 5)
- Создание форм (урок 7)
- CSS основы и селекторы (уроки 8-9)
- Цвета и градиенты (урок 10)
- Типографика и шрифты (урок 11)
- Box Model (урок 12)
- Позиционирование элементов (урок 13)

Этот проект объединяет все изученные концепции в единое целое и дает практический опыт создания реального веб-сайта!