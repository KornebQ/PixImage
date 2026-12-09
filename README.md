# PixImage

Turn any picture into a mosaic of letters, digits and geometric shapes.
Each element takes the color of the image beneath it, so together they rebuild the original picture.

**Live demo: https://kornebq.github.io/PixImage/**

**English** · [Українська](#українська)

![PixImage — English interface](docs/screenshot-en.jpg)

## Features

- Load an image by browsing, drag & drop, or pasting from the clipboard (Ctrl+V)
- Build from your own characters (letters, digits, any symbols) and 24 geometric shapes: circle, square, triangle, star, ring, cross, flower, target, chevrons and more
- Color or black & white output
- **Random** layout (scattered elements, adjustable density) or **Grid** layout (pixel-like cells with an adjustable gap; some elements can cover 2×2, 3×3 and bigger blocks of cells)
- **ASCII** layout: a grid of monospace characters ` .:-=+*#%@` picked by brightness
- Min / max element size, max output size (the longer side), random rotation
- Background: preset colors, a custom color, or transparent
- Live progress while generating, with a Stop button
- Zoom the result with the mouse wheel, drag to pan, double-click to reset
- Download the result as PNG (transparency is kept)
- Set an animation length above 0 s and every generation is also recorded as a video (MP4 or WebM, depending on the browser) ready to download
- Aspect ratio: original, 9:16 for Stories, Reels and TikTok, 4:5 and 1:1 for posts, 16:9 for YouTube (the photo is cropped from the center)
- Slideshow: "+" adds a new frame generated from the current photo (use Replace to give it another photo), play frames at a chosen FPS, duplicate or delete frames and save the slideshow as a video

  ![Slideshow in PixImage](docs/slideshow-v2.gif)

- Interface in English and Ukrainian

Everything runs in your browser. Images are never uploaded or saved anywhere.

## Usage

It is a single HTML file with no build step and no dependencies:

1. Download or clone the repository.
2. Open `index.html` in a modern browser (Chrome, Edge, Firefox, Safari).

To put it online, enable **GitHub Pages** for the repository (Settings → Pages → deploy from the `main` branch, root folder).

Fonts (Inter, Space Grotesk) load from Google Fonts. Offline, the page falls back to system fonts and works the same.

## License

[MIT](LICENSE)

---

## Українська

PixImage перетворює будь-яке зображення на мозаїку з літер, цифр і геометричних фігур.
Кожен елемент набуває кольору зображення під ним, тож разом вони відтворюють оригінал.

![PixImage — український інтерфейс](docs/screenshot-uk.jpg)

Онлайн-версія: **https://kornebq.github.io/PixImage/**

### Можливості

- Завантаження зображення: вибір файлу, перетягування або вставка з буфера обміну (Ctrl+V)
- Власні символи (літери, цифри, будь-які знаки) і 24 геометричні фігури: коло, квадрат, трикутник, зірка, кільце, хрест, квітка, мішень, шеврони та інші
- Кольоровий або чорно-білий результат
- Розташування **Випадково** (з регулюванням щільності) або **Сітка** (клітинки як пікселі, з відступом; деякі елементи можуть займати блоки 2×2, 3×3 і більше)
- Режим **ASCII**: сітка моноширинних символів ` .:-=+*#%@`, дібраних за яскравістю
- Мінімальний і максимальний розмір елементів, макс. розмір результату (довша сторона), випадковий поворот
- Фон: готові кольори, свій колір або прозорий
- Прогрес генерації в реальному часі та кнопка зупинки
- Масштабування результату колесом миші, перетягування, скидання подвійним кліком
- Завантаження результату у PNG (прозорість зберігається)
- Задайте тривалість анімації більше 0 с, і кожна генерація також записується у відео (MP4 або WebM, залежно від браузера) для завантаження
- Співвідношення сторін: оригінал, 9:16 для сторіс, Reels і TikTok, 4:5 та 1:1 для постів, 16:9 для YouTube (фото обрізається від центру)
- Слайдшоу: «+» додає новий кадр, згенерований із поточного фото (через «Замінити» можна дати йому інше фото), відтворюйте кадри із потрібним FPS, дублюйте чи видаляйте кадри та збережіть слайдшоу у відео

  ![Слайдшоу в PixImage](docs/slideshow-v2.gif)

- Інтерфейс англійською та українською

Усе працює у браузері. Зображення нікуди не завантажуються і не зберігаються.

### Як користуватися

Це один HTML-файл без збирання та залежностей:

1. Завантажте або клонуйте репозиторій.
2. Відкрийте `index.html` у сучасному браузері.

Щоб опублікувати онлайн, увімкніть **GitHub Pages** у налаштуваннях репозиторію (Settings → Pages → гілка `main`, коренева папка).

### Ліцензія

[MIT](LICENSE)
