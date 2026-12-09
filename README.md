# PixImage

Turn any picture into a mosaic of letters, digits and geometric shapes.
Each element takes the color of the image beneath it, so together they rebuild the original picture.

**Live demo: https://kornebq.github.io/PixImage/**

**English** · [Українська](#українська)

![PixImage — English interface](docs/screenshot-en.jpg)

## Features

- Load an image by browsing, drag & drop, or pasting from the clipboard (Ctrl+V)
- Build from your own characters (letters, digits, any symbols) and shapes: circle, square, triangle, star
- Color or black & white output
- **Random** layout (scattered elements, adjustable density) or **Grid** layout (pixel-like cells with an adjustable gap)
- Min / max element size, output width, random rotation
- Background: preset colors, a custom color, or transparent
- Live progress while generating, with a Stop button
- Zoom the result with the mouse wheel, drag to pan, double-click to reset
- Download the result as PNG (transparency is kept)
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
- Власні символи (літери, цифри, будь-які знаки) і фігури: коло, квадрат, трикутник, зірка
- Кольоровий або чорно-білий результат
- Розташування **Випадково** (з регулюванням щільності) або **Сітка** (клітинки як пікселі, з відступом)
- Мінімальний і максимальний розмір елементів, ширина результату, випадковий поворот
- Фон: готові кольори, свій колір або прозорий
- Прогрес генерації в реальному часі та кнопка зупинки
- Масштабування результату колесом миші, перетягування, скидання подвійним кліком
- Завантаження результату у PNG (прозорість зберігається)
- Інтерфейс англійською та українською

Усе працює у браузері. Зображення нікуди не завантажуються і не зберігаються.

### Як користуватися

Це один HTML-файл без збирання та залежностей:

1. Завантажте або клонуйте репозиторій.
2. Відкрийте `index.html` у сучасному браузері.

Щоб опублікувати онлайн, увімкніть **GitHub Pages** у налаштуваннях репозиторію (Settings → Pages → гілка `main`, коренева папка).

### Ліцензія

[MIT](LICENSE)
