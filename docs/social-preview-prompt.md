# Social preview ProML

Файл для загрузки: [assets/sovial_preview.png](../assets/sovial_preview.png). Имя сохранено в точности по запросу.

- Размер: **1280 × 640 px**, соотношение 2:1.
- Формат: PNG с непрозрачным фоном, 256-цветная палитра.
- Размер файла: **397 263 байта**.
- Генерация: встроенный **imagegen**, без CLI/API fallback.
- Референс персонажа и стиля: [существующий маскот](../assets/proml-gopher.png).
- Финализация: уменьшение исходника 1774 × 887 до целевого размера без кадрирования, Lanczos-ресэмплинг и оптимизация PNG-палитры.

GitHub рекомендует 1280 × 640 px и файл меньше 1 MB; итоговый файл укладывается в эти параметры. Загрузка Social preview выполняется отдельно в настройках репозитория. [Официальная инструкция GitHub](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/customizing-your-repositorys-social-media-preview).

## Финальный prompt

```text
Use case: ads-marketing. Asset type: final GitHub repository social preview for the Russian practical AI engineering course ProML. Generate one polished horizontal PNG banner, exact canvas 1280 by 640 pixels, aspect ratio 2:1, opaque full-bleed background.

Input image 1 is a character and brand style reference, NOT an edit target. Use its distinctive original robotic cyan-blue Go gopher: rounded ears, two front teeth, expressive confident friendly eyes, one cyan cybernetic eye, graphite and titanium armor with subtle cyan circuit light and a geometric neural chest core. Preserve the recognizable mascot personality and premium dimensional illustrated material language. Do not copy a military theme. Do not modify the source logo file.

Art direction: a striking premium developer-course cover that feels like the same brand as the reference. Deep navy and graphite background, restrained luminous cyan circuitry, a few geometric neural nodes, brushed metal and small warm gold accents. An elegant visual progression from a microchip/circuit motif toward a neural network and a small abstract code bracket motif, all subordinate to the mascot and title. Refined graphic design, strong controlled contrast, crisp silhouettes, clean negative space. No clutter, no stock-photo feel, no tiny UI screenshots.

Composition: mascot and a refined partial gold/cyan circular emblem occupy the left approximately 43% of the banner, fully contained with comfortable padding; the gopher face and torso are large and expressive. Right side contains the typography in a coherent left-aligned layout. Respect at least 48 px safe margin on all edges. Keep all important elements inside the canvas; no cut-off title or ears.

Render these exact three text elements only, perfectly spelled, large and readable:
1. "ProML" — the dominant brand name on the right, very large bold premium contemporary sans-serif, clean near-white with a restrained warm gold or cyan accent.
2. "ОТ ЖЕЛЕЗА" then line break "ДО ИНФЕРЕНСА" — substantial uppercase Cyrillic subtitle below the brand. Require exact Cyrillic spelling and clear letterforms.
3. "Go · AI · MLOps" — smaller but clearly legible supporting line below.
No extra text or duplicate ProML lettering on the emblem; use the reference emblem as a visual idea and the mascot as the main reference. No watermark, no company logos, no weapons, no pink/purple gradient, no claims about guaranteed jobs. Output a finished beautiful social card, not a mockup on a device.
```
