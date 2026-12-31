<p align="center">
  <img src="assets/icon.png" width="88" alt="Liquid Glass" />
</p>

<h1 align="center">Yandex Music · Liquid Glass</h1>

<p align="center">
  <strong>True Glass · Wobbly · Audio-reactive</strong><br />
  Неофициальная модификация десктопного приложения «Яндекс Музыка» с живым эффектом жидкого стекла
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-5.121.2-8b5cf6?style=for-the-badge" alt="version" />
  <img src="https://img.shields.io/badge/glass-True%20Glass%20Wobbly-38bdf8?style=for-the-badge" alt="glass" />
  <img src="https://img.shields.io/badge/platform-Windows%20x64-22c55e?style=for-the-badge" alt="platform" />
  <img src="https://img.shields.io/badge/license-EPL--2.0-f59e0b?style=for-the-badge" alt="license" />
</p>

<br />

![Интерфейс Yandex Music Liquid Glass](assets/hero.png)

> [!NOTE]
> Это визуальная и функциональная модификация клиента Яндекс Музыки на базе
> [YandexMusicBetaMod](https://github.com/Stephanzion/YandexMusicBetaMod/),
> дополненная темой **Liquid Glass (True Glass Wobbly v5)**: настоящая прозрачность,
> multilayer-блюр, отражения, зерно, 3D-наклон окна и аудиореактивная обложка трека.

---

## Что нового

- **Текст песни без Plus**: нативный экран текста работает через Musixmatch (основной) + LRCLIB/Genius (fallback), без отдельного Python-бэкенда.
- **Пословная подсветка**: режим «Слова / Обычный» для нативного текста, анимация активной строки и слов.
- **Dynamic Island (Динамический остров)**: отдельное always-on-top окно поверх всех приложений с текущей строкой, обложкой, прогрессом и контролами; скрывается/показывается из настроек.
- **Синхронизация текста**: позиция берётся из <audio>.currentTime (точнее React-таймкода), добавлен ручной сдвиг ±0.2с / 0 (custom-themes/lyricsOffset) в панели шестерёнки обложки.
- **Волна на обложке стала живее**: 5 стилей (Авто, Волна, Сияние, Импульс, Лента, Орбита), 8 палитр, звуковые триггеры (Бас, Середина, Высокие, Пик) с визуальными вспышками.
- **Оптимизация рендера**: снижена нагрузка волны/острова (72 bands / 128 steps, DPR 1/1.25, FPS 24-40, скан аудио раз в 2с, реже DOM/observer/poll, sync острова 300мс).

---

## Что делает этот мод особенным

| Эффект | Как работает |
| --- | --- |
| **True Glass** | Полностью прозрачный фон окна, многослойный ackdrop-filter, внутренние блики, тонкая обводка и плёночное зерно поверх интерфейса |
| **3 режима блюра** | Beautiful (24px, насыщенный), Soft (36px, мягкий и темнее), Transparent (без размытия) |
| **Eco Mode** | Снижает нагрузку на GPU: убирает блюр с карточек и ставит анимации на паузу, когда окно теряет фокус |
| **Wobbly-физика** | Окно наклоняется за курсором в 3D (perspective(1250px), otateX/rotateY до ±8°) и возвращается с пружинным OVERSHOOT за 620 мс |
| **Аудиореактивный ободок** | Canvas-визуализация спектра вокруг обложки трека в блоке «Моя волна»: стили, палитры, звуковые триггеры, настройка света/высоты и сдвига текста |
| **Обложка в стекле** | Текущая обложка и средний цвет трека окрашивают фон и «Мою волну», заменяя стандартную анимацию |
| **Текст песни без Plus** | Нативный экран текста + Musixmatch/LRCLIB/Genius, пословная подсветка и ручная подстройка синхронизации |
| **Dynamic Island** | Текст текущей строки поверх всех окон с обложкой/контролами; нативный экран текста остаётся доступным |
| **Светлая и тёмная тема** | Отдельные стеклянные палитры для ym-light-theme и ym-dark-theme, 6 акцентных цветов |

---

## Галерея

> Все изображения ниже — реальные скриншоты работающего приложения.

### Режимы размытия и Eco Mode

![Три режима размытия](assets/blur-modes.png)

Переключаются в меню мода в реальном времени без перезапуска приложения.
Eco Mode можно включить вместе с любым из трёх режимов: он оставляет стекло на панелях,
но убирает тяжёлое размытие с карточек и отключает эффекты в неактивном окне.

### Живой ободок обложки

![Аудиореактивный ободок](assets/audio-ring.png)

Над обложкой в «Моей волне» появляется шестерёнка с компактной панелью **«Ободок»**:
ползунки **«Свет»** и **«Высота»**, выбор стиля волны, палитры, звуковые триггеры
(Бас / Середина / Высокие / Пик) и сдвиг текста (-0.2с / 0 / +0.2с).
Значения сохраняются между запусками.

### Wobbly-наклон

![Wobbly-физика](assets/wobbly.png)

Движение курсора плавно деформирует весь интерфейс, а при остановке
пружинная кривая cubic-bezier(.16, 1.52, .34, 1) возвращает окно в состояние покоя.
Эффект уважает системную настройку prefers-reduced-motion и автоматически отключается в Eco Mode.

### Меню мода

![Меню мода и настройки темы](assets/mod-menu.png)

Кнопка **«Меню мода»** закреплена в нижней части левого сайдбара, над блоком профиля.
В разделе **«Интерфейс и тема»** доступны переключатель жидкого стекла, акцентная палитра,
режим текста песни (Слова / Обычный), переключатель Динамический остров,
замена цветов плеера, отключение анимации «Моей волны», скрытие метки 18+ и отдельных разделов меню.

---

## Возможности базового мода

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

## Полная сборка в репозитории

Готовый установщик и полный портативный архив доступны в [Releases](https://github.com/Gegena1/-Liquid-Glass/releases/tag/v5.121.2-liquid-glass-wobbly):

- **Только exe приложения** — YandexMusicLiquidGlass-True-Glass-Wobbly-v5.exe (195 МБ): исходный Яндекс Музыка Liquid Glass.exe без папки; для запуска нужны esources\app.asar и остальные файлы сборки из портативного архива.
- **Установщик одним .exe** — YandexMusicLiquidGlass-True-Glass-Wobbly-v5-Setup.exe (~362 МБ): распаковывает полную сборку в %LOCALAPPDATA% и запускает приложение.
- **Портативный архив** — YandexMusicLiquidGlass-True-Glass-Wobbly-v5-portable.zip (~362 МБ).
- **Частями в репозитории** (distrib/YandexMusicLiquidGlass-v5-portable.zip.part001 … part005), так как GitHub ограничивает размер одного файла в Git 100 МБ. Собрать архив:

```powershell
Get-ChildItem distrib\YandexMusicLiquidGlass-v5-portable.zip.part* | Sort-Object Name |
  ForEach-Object { Get-Content .FullName -AsByteStream -Raw } |
  Set-Content YandexMusicLiquidGlass-True-Glass-Wobbly-v5-portable.zip -AsByteStream
```

Каталог pp/ содержит отдельные файлы сборки размером до 100 МБ (DLL, ресурсы, fmpeg.exe, локали и т. д.);
файлы крупнее 100 МБ (Яндекс Музыка Liquid Glass.exe, esources\app.asar и его бэкапы) входят в портативный архив.

---

## Установка

1. Скачайте YandexMusicLiquidGlass-True-Glass-Wobbly-v5-Setup.exe из раздела Releases (или распакуйте портативный архив).
2. Запустите .exe и дождитесь распаковки и запуска клиента.
3. Откройте приложение и войдите в аккаунт Яндекс Музыки.
4. Нажмите **«Меню мода»** в нижней части левого сайдбара.
5. Откройте **«Интерфейс и тема»**, включите **«Собственная тема»** и **«Жидкое стекло»**.
6. Выберите акцентный цвет, режим блюра, стиль волны/палитру и режим текста песни.

> [!TIP]
> Для отключения собственной темы требуется перезагрузка приложения.
> Переключатель «Жидкое стекло», блюр, Eco Mode, Dynamic Island и настройки ободка применяются мгновенно.

---

## Конфигурация

Настройки хранятся в electron-store и читаются рендерером через window.yandexMusicMod:

| Ключ | Значение по умолчанию | Описание |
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
| custom-themes/avatarRingPalette | uto | Палитра волны: uto/spectrum/sunset/ocean/neon/aurora/fire/ice |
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

## Структура репозитория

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

## Благодарности

- [Yandex Music](https://music.yandex.ru/download/) — исходное приложение
- [Stephanzion / YandexMusicBetaMod](https://github.com/Stephanzion/YandexMusicBetaMod/) — базовая модификация и меню мода
- [Gegena1 / -Liquid-Glass](https://github.com/Gegena1/-Liquid-Glass) — репозиторий и лицензия проекта
- Electron, Chromium, FFmpeg и сообщество открытого ПО

---

## Дисклеймер и лицензия

Проект не является официальным продуктом Яндекса и не связан с компанией.
Используйте модификацию на свой страх и риск: она может нарушать условия использования сервиса.

Распространяется по лицензии [EPL-2.0](LICENSE).