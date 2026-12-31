# Уведомления о сторонних компонентах и лицензиях

Проект содержит код, производный от сторонних проектов с открытым исходным кодом. В соответствии с требованиями лицензий исходных проектов приводятся следующие сведения.

---

## Kyant0 / AndroidLiquidGlass

- **Источник**: https://github.com/Kyant0/AndroidLiquidGlass
- **Лицензия**: Apache License 2.0
- **Копия лицензии**: [`licenses/Apache-2.0.txt`](licenses/Apache-2.0.txt)

**Затронутые файлы**

| Файл | Описание |
|------|------|
| `app/src/main/kotlin/com/coloros16/liquidglass/liquidglass/LiquidGlassShader.kt` | Шейдер жидкого стекла основного модуля |
| `demo/src/main/kotlin/com/coloros16/liquidglass/demo/liquidglass/LiquidGlassShader.kt` | Отдельный проверочный demo (алгоритм совпадает с основным модулем) |

**Описание изменений**

Исходный проект реализован на Kotlin Multiplatform + Skiko (SkSL). Алгоритм жидкого стекла перенесён в Android AGSL (`RuntimeShader`) и адаптирован к конвейеру рендеринга Android и сценариям ColorOS:

1. **Переписан язык шейдера**: алгоритмы SDF-скруглённого прямоугольника, спектральной дисперсии, направленных краевых бликов и vibrancy перенесены со SkSL на AGSL.
2. **Координаты выборки вычисляются вручную**: `localMatrix` у Android `BitmapShader` не действует в uniform shader `RuntimeShader`. Поэтому `uSourceRect`／`uSourceLowResRect` передаются явно, а координаты выборки вычисляет функция шейдера `srcCoord()`.
3. **Добавлен путь выборки с низким разрешением** (`uSourceLowRes`) для уменьшения затрат при размытии с пониженной частотой дискретизации.
4. **Разделены радиусы скругления и размытия** (`uCornerRadius`／`uBlurRadius`) для соответствия фактическим скруглениям системных элементов.
5. **Добавлены параметры адаптации ColorOS**: цвет и альфа маски (`uMaskColor`／`uMaskAlpha`), смещение параллакса (`uParallax`), обрезка расширенной области MetaBall (`uMaskRect`／`uMaskCornerRadius`) и другие uniform-параметры.
6. Добавлена обработка **CONIC-скруглений** (плавных скруглений ColorOS), отсутствующая в исходном проекте.

В соответствии с разделом 4 Apache License 2.0 в указанных файлах сохранены уведомления об авторских правах и лицензии исходного проекта; сведения об изменениях приведены здесь.

---

## Dear ImGui

- **Источник**: Dear ImGui (локальная vendored-копия: ядро взято из `jni/` проекта-образца `and-imgui-injert-kuangjia`, backend OpenGL ES 3 — из архива «三角洲翼龙»)
- **Лицензия**: MIT License, Copyright (c) 2014-2024 Omar Cornut
- **Копия лицензии**: [`tools/lgball/imgui/LICENSE.txt`](tools/lgball/imgui/LICENSE.txt)

**Затронутые файлы**

| Файл | Описание |
|------|------|
| `tools/lgball/imgui/imgui*.cpp` / `imgui*.h` / `imstb_*.h` / `imgui_internal.h` | Ядро Dear ImGui (1.91.5 WIP) |
| `tools/lgball/imgui/backends/imgui_impl_opengl3.*` | Backend рендеринга OpenGL ES 3.0 |

**Описание изменений**

Исходный код upstream не изменялся и включён в проект без изменений. Он компилируется с `IMGUI_IMPL_OPENGL_ES3` с помощью `tools/lgball/build.sh` и статически связывается с бинарным файлом `lgball`.

---

## Noto Sans SC

- **Источник**: шрифт Google Noto (выпущен по SIL Open Font License 1.1)
- **Лицензия**: SIL Open Font License 1.1
- **Копия лицензии**: [`tools/lgball/imgui/font/OFL-1.1.txt`](tools/lgball/imgui/font/OFL-1.1.txt)

**Затронутые файлы**

| Файл | Описание |
|------|------|
| `tools/lgball/imgui/font/NotoSansSC-Regular.ttf` | Исходный шрифт (только для локальной повторной генерации, не распространяется в составе пакета) |
| `tools/lgball/imgui/font_data.h` | Встроенный результат подмножества, созданный fontTools (104 кодовые точки = ASCII + символы панели, 19208 B), включён в бинарный файл `lgball` |
| `tools/lgball/imgui/gen_font.py` | Скрипт создания подмножества шрифта |

**Описание изменений**

Выполнено только выделение подмножества символов с помощью fontTools subset; данные глифов не изменялись. OFL 1.1 разрешает распространение подмножеств. В бинарный файл включена константа уведомления о лицензии шрифта `lgball_font_notice` (выводится в журнале во время выполнения и доступна для поиска в бинарном файле).

---

## XZ Embedded

- **Источник**: https://github.com/tukaani-project/xz-embedded (`linux/lib/xz/` и `userspace/`)
- **Лицензия**: 0BSD
- **Копия лицензии**: [`trampoline/vendor/xz-embedded/COPYING`](trampoline/vendor/xz-embedded/COPYING)

**Затронутые файлы**

| Файл | Описание |
|------|------|
| `trampoline/vendor/xz-embedded/xz.h` / `xz_private.h` / `xz_config.h` / `xz_lzma2.h` / `xz_stream.h` | Заголовочные файлы upstream, включены без изменений |
| `trampoline/vendor/xz-embedded/xz_dec_stream.c` / `xz_dec_lzma2.c` | Контейнерный слой .xz и декодер LZMA2, включены без изменений |
| `trampoline/vendor/xz-embedded/xz_crc32.c` / `xz_crc64.c` / `xz_sha256.c` | Реализации проверки целостности, включены без изменений |
| `trampoline/vendor/xz-embedded/xz_dec_syms.c` | Список экспортируемых символов upstream (не компилируется в этом проекте) |
| `trampoline/vendor/xz-embedded/lg_xz_config.h` | **Добавлен этим проектом**: конфигурация компиляции (один вызов + поддержка всех четырёх типов check) |

**Назначение и описание изменений**

Загрузчику требуется распаковывать ELF `.gnu_debugdata` (сжатую xz мини-таблицу символов) внутри системного процесса, чтобы находить адреса функций. Встроенная в устройство библиотека распаковки является производной от 7-Zip и не предоставляет стандартного API, поэтому для устранения внешней зависимости включён этот декодер.

Исходные файлы upstream **не изменялись**. В проект добавлены только конфигурационный заголовок `lg_xz_config.h` и тонкая обёртка `trampoline/xzdec.c` (единая внешняя точка входа `lg_xz_decode`), статически включённые в `trampoline.so`.

---

## Другие зависимости

Сторонние библиотеки, подключаемые проектом через Gradle (AndroidX, Material Components, стандартная библиотека Kotlin, LibXposed API и др.), распространяются в соответствии с собственными лицензиями. Уведомления включаются в распространяемые артефакты зависимостей.

## Android Developers / AOSP · Снимки GPU bitmap

Порядок использования ресурсов HardwareRenderer, ImageReader и HardwareBuffer в функции частиц уведомлений основан на [примере ускоренной обработки изображений Android Developers](https://developer.android.com/guide/topics/renderscript/migrate). Код примера предоставляется по Apache License 2.0 в соответствии с [лицензией сайта Android](https://developer.android.com/license); копия находится в licenses/Apache-2.0.txt. Соответствующая реализация — ParticleDissolveHook.kt, дата изменения 2026-10-29. Добавлены отмена, ограничение очереди и обработка жизненного цикла окна уведомлений. Поле частиц и AGSL-дробление реализованы независимо в рамках этой работы и продолжают распространяться по GPLv3 проекта.

---

## Материалы для фото-стилей AOD (последовательности кадров на зелёном фоне)

- **Источник**: заводская прошивка FlymeOS 12.6.0.0A для Meizu 22 / компонент обоев 13.0.5 / UI 3.5.45 (локальное дерево ссылочных материалов `reference/OpenAlive/vendor/flyme/provenance.json` содержит сведения об устройстве, версиях и SHA-256 каждого файла).
- **Статус**: системные материалы анимации AOD, **не распространяются по лицензии открытого исходного кода**. В проекте используются только как локальные материалы для воспроизведения эффекта; разрешение на повторное распространение отсутствует.

**Затронутые файлы**

| Путь | Описание |
|------|------|
| `app/src/main/assets/aod/photo/leave_light/` | Последовательность «След света» (61 кадр + start/end, 720², 120fps) |
| `app/src/main/assets/aod/photo/moon/` | Последовательность «Звёзды и луна» (32 кадра + start/end, 720², 60fps) |
| `app/src/main/assets/aod/photo/door/` | Последовательность «Лёгкое пробуждение» (41 кадр + start/end, 720², 60fps) |
| `app/src/main/assets/aod/photo/mountain/` | Последовательность «Горы» (43 кадра + start/end, 1080², 60fps) |
| `app/src/main/assets/aod/photo/galaxy/` | Последовательность «Галактика» (56 кадров + start/end, 1080², 60fps) |

**Описание изменений**

Данные пикселей материалов не изменялись; файлы только распакованы в пакет без преобразования (`zlib` RGB8 mask: канал R — основной цвет, G — окно обоев, B — белый цвет). Во время выполнения `PhotoSceneRenderer` выполняет композицию с цветовым ключом. Для публичного выпуска, затрагивающего повторное распространение этих материалов, сначала необходимо получить разрешение или заменить их самостоятельно созданными материалами.

## Протокол моста текстов песен Lyricon (io.github.proify.lyricon)

| Пункт | Описание |
|------|------|
| Upstream | https://github.com/proify/Lyricon (открытый мост текстов песен) |
| Способ использования | **Совместимость протокола, без копирования кода**: `hook/SeedlingLyricsBridge.kt` независимо реализует обмен Binder в соответствии с опубликованными Lyricon broadcast action (`REGISTER_PROVIDER`／`CENTRAL_BOOT_COMPLETED`) и дескрипторами AIDL (`IProviderBinder`／`IRemoteService`／`IRemotePlayer`), чтобы модуль мог выступать потребителем текстов песен и подключаться к приложениям-поставщикам экосистемы Lyricon. |
| Причина сохранения строк | `io.github.proify.lyricon.*` — идентификаторы межпроцессного IPC (broadcast action／Binder descriptor). Для совместимости протокола они должны совпадать посимвольно и не являются отображаемым указанием бренда. |

## Текстуры 3D-сцен (Земля / Марс / Сатурн)

| Пункт | Описание |
|------|------|
| Источник | Публичная библиотека текстур [Solar System Scope](https://www.solarsystemscope.com/textures/) |
| Лицензия | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Атрибуция | Solar System Scope (https://www.solarsystemscope.com) |
| Изменения | Исходные JPG/PNG перекодированы в WebP и распространяются в составе пакета; содержимое пикселей не изменялось |
| Файлы | `app/src/main/assets/wallpaper/earth_day.webp`, `mars_day.webp`, `saturn_day.webp`, `saturn_ring.webp` |

Также включена [Earth Night Map 2K](https://www.solarsystemscope.com/textures/download/2k_earth_nightmap.jpg) от Solar System Scope, распространяемая по той же лицензии [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Исходное изображение не изменялось и сохранено как `app/src/main/assets/wallpaper/earth_night.jpg`. Дневная и ночная текстуры смешиваются во время выполнения в зависимости от освещения и используются для панорамного AOD и динамических обоев.

## Текстуры поверхности Луны (albedo / normal)

| Пункт | Описание |
|------|------|
| Источник | Публичные изображения поверхности Луны NASA Lunar Reconnaissance Orbiter Camera (LROC) |
| Лицензия | Общественное достояние (руководство NASA по использованию медиаматериалов) |
| Изменения | Перекодированы в WebP и распространяются в составе пакета; содержимое пикселей не изменялось |
| Файлы | `app/src/main/assets/wallpaper/moon_albedo.webp`, `moon_normal.webp` |

Текстуры используются только для 3D-обоев с Луной и отрисовки лунной поверхности в AOD.
