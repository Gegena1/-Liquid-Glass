<p align="center">
  <img src="assets/icon.png" width="96" alt="Liquid Glass" />
</p>

<h1 align="center">Yandex Music · Liquid Glass</h1>

<p align="center">
  <strong>True Glass · Wobbly · Audio-reactive · Lyrics</strong><br />
  Неофициальная модификация десктопного клиента «Яндекс Музыка» с живым стеклянным интерфейсом, текстом песни без Plus и Dynamic Island.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-5.121.2-8b5cf6?style=for-the-badge" alt="version" />
  <img src="https://img.shields.io/badge/glass-True%20Glass%20Wobbly-38bdf8?style=for-the-badge" alt="glass" />
  <img src="https://img.shields.io/badge/platform-Windows%20x64-22c55e?style=for-the-badge" alt="platform" />
  <img src="https://img.shields.io/badge/license-EPL--2.0-f59e0b?style=for-the-badge" alt="license" />
</p>

<p align="center">
  <a href="https://github.com/Gegena1/-Liquid-Glass/releases/tag/v5.121.2-lyrics-island-wave"><b>Скачать</b></a> ·
  <a href="#-что-нового">Что нового</a> ·
  <a href="#-галерея">Галерея</a> ·
  <a href="#-установка">Установка</a>
</p>

<p align="center">
  <img src="assets/hero.png" alt="Интерфейс Yandex Music Liquid Glass" width="100%" />
</p>

> [!NOTE]
> Это визуальная и функциональная модификация клиента Яндекс Музыки на базе
> [YandexMusicBetaMod](https://github.com/Stephanzion/YandexMusicBetaMod/),
> дополненная темой **Liquid Glass (True Glass Wobbly v5)**: настоящая прозрачность,
> multilayer-блюр, 3D-наклон окна, аудиореактивная обложка, текст песни без Plus и Dynamic Island.

---

## ✨ Что нового

<table>
  <tr>
    <td><b>🎤 Текст без Plus</b><br/>Нативный экран текста работает через Musixmatch (основной) + LRCLIB/Genius (fallback), без отдельного Python-бэкенда.</td>
    <td><b>🫧 Dynamic Island</b><br/>Отдельное always-on-top окно поверх всех приложений: текущая строка/слово, обложка, прогресс и управление треком.</td>
  </tr>
  <tr>
    <td><b>📝 Пословная подсветка</b><br/>Режимы <code>Слова / Обычный</code> для нативного текста, плавная анимация активной строки и слов.</td>
    <td><b>⏱️ Точный sync</b><br/>Позиция берётся из <code>&lt;audio&gt;.currentTime</code>, добавлен ручной сдвиг <code>-0.2с / 0 / +0.2с</code> (<code>custom-themes/lyricsOffset</code>).</td>
  </tr>
  <tr>
    <td><b>🌊 Живая волна</b><br/>5 стилей (<code>Авто/Волна/Сияние/Импульс/Лента/Орбита</code>), 8 палитр и звуковые триггеры (<code>Бас/Середина/Высокие/Пик</code>).</td>
    <td><b>⚡ Оптимизация</b><br/>Снижена нагрузка рендера: 72 bands / 128 steps, DPR 1/1.25, 24–40 FPS, аудио-скан раз в 2с, реже DOM/observer/poll, island sync 300мс.</td>
  </tr>
</table>

---

## 🧊 Что делает этот мод особенным

| Эффект | Как работает |
| --- | --- |
| **True Glass** | Полностью прозрачный фон окна, многослойный ackdrop-filter, внутренние блики, тонкая обводка и плёночное зерно поверх интерфейса |
| **3 режима блюра** | Beautiful (24px, насыщенный), Soft (36px, мягкий и темнее), Transparent (без размытия) |
| **Eco Mode** | Снижает нагрузку на GPU: убирает блюр с карточек и ставит анимации на паузу, когда окно теряет фокус |
| **Wobbly-физика** | Окно наклоняется за курсором в 3D (perspective(1250px), otateX/rotateY до ±8°) и возвращается с пружинным overshoot за 620 мс |
| **Аудиореактивный ободок** | Canvas-визуализация спектра вокруг обложки: стили, палитры, звуковые триггеры, настройка света/высоты и сдвига текста |
| **Текст песни без Plus** | Нативный экран текста + Musixmatch/LRCLIB/Genius, пословная подсветка и ручная подстройка синхронизации |
| **Dynamic Island** | Текущая строка поверх всех окон с обложкой/контролами; нативный экран текста остаётся доступным |
| **Обложка в стекле** | Текущая обложка и средний цвет трека окрашивают фон и «Мою волну», заменяя стандартную анимацию |
| **Светлая и тёмная тема** | Отдельные стеклянные палитры для ym-light-theme и ym-dark-theme, 6 акцентных цветов |

---

## 🖼️ Галерея

> Все изображения ниже — реальные скриншоты работающего приложения.

### Меню мода и настройки

<p align="center">
  <img src="assets/mod-menu.png" alt="Меню мода и настройки темы" width="100%" />
</p>

Кнопка **«Меню мода»** закреплена в нижней части левого сайдбара. В разделе **«Интерфейс и тема»** доступны:
жидкое стекло, акцент, режим текста песни (Слова / Обычный), переключатель **Dynamic Island**,
замена цветов плеера, режимы блюра, Eco Mode и скрытие разделов/метки 18+.

### Живой ободок обложки

<p align="center">
  <img src="assets/audio-ring.png" alt="Аудиореактивный ободок обложки" width="72%" />
</p>

Шестерёнка на обложке открывает панель **«Ободок»**: Свет, Высота, стиль волны, палитра,
звуковые триггеры (Бас / Середина / Высокие / Пик) и сдвиг текста (-0.2с / 0 / +0.2с).
Настройки сохраняются между запусками.

### Режимы размытия и Eco Mode

<p align="center">
  <img src="assets/blur-modes.png" alt="Три режима размытия" width="100%" />
</p>

Режимы Beautiful / Soft / Transparent переключаются в реальном времени без перезапуска.
Eco Mode оставляет стекло на панелях, но снижает нагрузку на карточках и в неактивном окне.

### Wobbly-наклон

<p align="center">
  <img src="assets/wobbly.png" alt="Wobbly-физика" width="100%" />
</p>

Окно плавно наклоняется за курсором, а возврат идёт с пружинной кривой cubic-bezier(.16, 1.52, .34, 1).
Эффект уважает prefers-reduced-motion и отключается в Eco Mode.

---

## 🧩 Возможности базового мода

Помимо Liquid Glass в сборку включены инструменты из YandexMusicBetaMod:

- **Текст песни без Plus** через Musixmatch/LRCLIB/Genius и нативный экран текста
- **Dynamic Island** с текущей строкой/словом, обложкой и управлением треком
- **Скачивание треков** через встроенный fmpeg-static (выбор качества и имени файла)
- **Discord Rich Presence** — отображение текущего трека в Discord
- **Автолайк** треков и **авто-выбор лучшего качества** потока
- **Смена шрифта и масштаба** интерфейса
- **Редактор пользовательского CSS**, DevTools и переключатель экспериментов
- **Тексты песен**, **зимний снегопад**, иконки и прочие мелкие улучшения

---

## 📦 Скачать

- **Новый релиз (патч):** [v5.121.2-lyrics-island-wave](https://github.com/Gegena1/-Liquid-Glass/releases/tag/v5.121.2-lyrics-island-wave) — pp.asar с текстом без Plus, Dynamic Island, новыми стилями волны и оптимизацией.
- **База (полная сборка):** [v5.121.2-liquid-glass-wobbly](https://github.com/Gegena1/-Liquid-Glass/releases/tag/v5.121.2-liquid-glass-wobbly) — установщик/портативный архив.

Готовая полная сборка:

- **Только exe приложения** — YandexMusicLiquidGlass-True-Glass-Wobbly-v5.exe (195 МБ): для запуска нужны esources\app.asar и остальные файлы сборки из портативного архива.
- **Установщик одним .exe** — YandexMusicLiquidGlass-True-Glass-Wobbly-v5-Setup.exe (~362 МБ): распаковывает полную сборку в %LOCALAPPDATA% и запускает приложение.
- **Портативный архив** — YandexMusicLiquidGlass-True-Glass-Wobbly-v5-portable.zip (~362 МБ).
- **Частями в репозитории** (distrib/...part001 … part005, лимит GitHub 100 МБ на файл):

```powershell
Get-ChildItem distrib\YandexMusicLiquidGlass-v5-portable.zip.part* | Sort-Object Name |
  ForEach-Object { Get-Content .FullName -AsByteStream -Raw } |
  Set-Content YandexMusicLiquidGlass-True-Glass-Wobbly-v5-portable.zip -AsByteStream
```

---

## 🚀 Установка

1. Скачайте YandexMusicLiquidGlass-True-Glass-Wobbly-v5-Setup.exe из Releases (или распакуйте портативный архив).
2. Запустите .exe и дождитесь распаковки/запуска клиента.
3. Войдите в аккаунт Яндекс Музыки.
4. Откройте **«Меню мода»** внизу левого сайдбара.
5. Включите **«Собственная тема»** и **«Жидкое стекло»**.
6. Настройте акцент, блюр, стиль/палитру волны, режим текста и Dynamic Island.

> [!TIP]
> Переключатели Liquid Glass, блюра, Eco Mode, Dynamic Island и настройки ободка применяются мгновенно.
> Для полного отключения собственной темы может потребоваться перезагрузка приложения.

---

## ⚙️ Конфигурация

Настройки хранятся в electron-store и читаются рендерером через window.yandexMusicMod:

| Ключ | По умолчанию | Описание |
| --- | --- | --- |
| custom-themes/enabled | alse | Включение собственной темы |
| custom-themes/liquidGlass | 	rue | Эффект жидкого стекла |
| custom-themes/accent | #fed42b | Акцентный цвет интерфейса |
| custom-themes/playerColorsReplace | 	rue | Замена цветов в плеере |
| custom-themes/blurEnabled | 	rue | Размытие фона |
| custom-themes/blurStyle | eautiful | eautiful / soft / 	ransparent |
| custom-themes/ecoMode | 	rue | Экономичный режим рендеринга |
| custom-themes/avatarRingLight | 62 | Яркость аудиореактивного ободка (0–100) |
| custom-themes/avatarRingHeight | 58 | Высота свечения ободка (0–100) |
| custom-themes/avatarRingStyle | uto | Стиль волны: uto/classic/aurora/bars/ribbon/orbit |
| custom-themes/avatarRingPalette | uto | Палитра: uto/spectrum/sunset/ocean/neon/aurora/fire/ice |
| custom-themes/avatarRingTriggers | ass,mid,high,peak | Звуковые триггеры ободка |
| custom-themes/lyricsOffset |   | Сдвиг синхронизации текста в мс (±3000) |
| custom-themes/lyricsWordMode | words | Режим текста песни: words / 
ormal |
| custom-themes/dynamicIsland | on | Dynamic Island поверх всех окон: on / off |
| custom-themes/disableVibeAnimation | alse | Отключить анимацию «Моей волны» |
| custom-themes/disableExplicitMark | 	rue | Скрыть уведомление 18+ |
| custom-themes/hideMenuItems | [] | Скрытые разделы (concerts, 
on-music, kids) |

---

## 🗂️ Структура репозитория

```text
.
├── assets/
│   ├── hero.png          # Главный скриншот интерфейса
│   ├── blur-modes.png    # Сравнение режимов размытия
│   ├── audio-ring.png    # Аудиореактивный ободок обложки
│   ├── wobbly.png        # Скриншоты 3D-наклона
│   ├── mod-menu.png      # Панель настроек мода
│   └── icon.png          # Иконка приложения
├── app/                  # Файлы полной сборки (<100 МБ)
├── distrib/              # Полный портативный архив, разделённый на части
├── LICENSE               # Eclipse Public License 2.0
└── README.md
```

---

## 🙌 Благодарности

- [Yandex Music](https://music.yandex.ru/download/) — исходное приложение
- [Stephanzion / YandexMusicBetaMod](https://github.com/Stephanzion/YandexMusicBetaMod/) — базовая модификация и меню мода
- [Gegena1 / -Liquid-Glass](https://github.com/Gegena1/-Liquid-Glass) — репозиторий и лицензия проекта
- Electron, Chromium, FFmpeg и сообщество открытого ПО

---

## ⚠️ Дисклеймер и лицензия

Проект не является официальным продуктом Яндекса и не связан с компанией.
Используйте модификацию на свой страх и риск: она может нарушать условия использования сервиса.

Распространяется по лицензии [EPL-2.0](LICENSE).