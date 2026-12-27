<p align="center">
  <img src="logo.png" alt="STORM MULTI-ICO CONVERTER" width="128" height="128"/>
</p>

<h1 align="center">STORM MULTI-ICO CONVERTER</h1>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%9F%D0%BB%D0%B0%D1%82%D1%84%D0%BE%D1%80%D0%BC%D0%B0-Windows_10_%2F_11-3b82f6?style=for-the-badge" alt="Платформа Windows 10 / 11"/>
  <img src="https://img.shields.io/badge/%D0%AF%D0%B7%D1%8B%D0%BA-Python-10b981?style=for-the-badge&logo=python&logoColor=white" alt="Язык Python"/>
  <img src="https://img.shields.io/badge/%D0%A4%D0%BE%D1%80%D0%BC%D0%B0%D1%82%D1%8B-ICO_%26_ICNS-8b5cf6?style=for-the-badge" alt="Форматы ICO & ICNS"/>
  <img src="https://img.shields.io/badge/%D0%92%D1%85%D0%BE%D0%B4-PNG_%2F_JPEG_%2F_SVG_%2F_WebP_%2F_BMP-06b6d4?style=for-the-badge" alt="Вход PNG / JPEG / SVG / WebP / BMP"/>
  <img src="https://img.shields.io/badge/%D0%A0%D0%B0%D0%B7%D0%BC%D0%B5%D1%80%D1%8B-16x16_--_256x256-f59e0b?style=for-the-badge" alt="Размеры 16x16 - 256x256"/>
  <img src="https://img.shields.io/badge/%D0%AD%D0%BA%D0%BE%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-STORM_SOFT-6366f1?style=for-the-badge" alt="Экосистема STORM SOFT"/>
</p>

## Описание

**STORM MULTI-ICO CONVERTER** - специализированная утилита экосистемы STORM SOFT для конвертации графических файлов (PNG, JPEG, SVG, WebP, BMP) в многослойные иконки Windows (ICO) и macOS (ICNS). Программа автоматически формирует набор стандартных разрешений от 16x16 до 256x256 в восходящем порядке слоев с сохранением прозрачности альфа-канала, PNG-сжатием крупных слоев и качественной фильтрацией при масштабировании. Поддерживаются пакетная обработка, перетаскивание файлов (Drag & Drop), добавление и объединение слоев и сохранение пользовательских настроек в `settings.json`.

## Происхождение и форки

Оригинальная разработка в составе экосистемы STORM SOFT.

## Описание технологического стека

- **Язык и среда выполнения**: Python (`stormmultiicoconverter.py`), пакетные скрипты запуска и сборки (`run.bat`, `build.bat`) и конфигурация `settings.json`.
- **Обработка графики**: Pillow (PIL), SixLabors.ImageSharp, SkiaSharp, двоичный кодировщик ICO/ICNS и фильтры масштабирования Lanczos3 / Bicubic.
- **Верификация и отладка**: набор тестовых и диагностических утилит `verify_ico_ascending.py`, `verify_append.py`, `verify_append_order.py`, `verify_64base.py`, `debug_mixed.py`, `debug_pillow.py`.
- **Интерфейс и взаимодействие**: графический интерфейс с поддержкой Drag & Drop и пакетной очереди.

## Ключевые возможности

- **Все стандартные размеры в одном ICO**: автоматическая генерация слоев 16x16, 24x24, 32x32, 48x48, 64x64, 128x128 и 256x256 с PNG-сжатием крупных слоев и корректным восходящим порядком записей.
- **Поддержка входных и выходных форматов**: импорт PNG, JPEG, SVG, WebP и BMP с сохранением альфа-канала и экспорт в многослойные Windows ICO и macOS ICNS.
- **Высокое качество масштабирования**: применение фильтров Lanczos3 и Bicubic для максимальной четкости мелких иконок без потери деталей.
- **Пакетный режим и Drag & Drop**: конвертация сотен изображений за один запуск, поддержка смешанных наборов разрешений и добавление новых размеров в существующую иконку.
- **Конфигурация и самопроверка**: хранение параметров в `settings.json` и встроенный набор скриптов проверки (`verify_ico_ascending.py`, `verify_append.py`, `verify_append_order.py`, `verify_64base.py`).

## Поддерживаемые платформы и форматы

- **Операционные системы**: Windows 10 и Windows 11 (x64).
- **Среда разработки и запуска**: Python (исполняемый модуль `stormmultiicoconverter.py` и автономная сборка `.exe` для Windows).

## Установка и запуск

- **Готовый релиз для Windows**: скачайте исполняемый файл `STORM_MULTI-ICO_CONVERTER.exe` (или архив `Portable.zip` / установщик `Setup.exe` при наличии в релизе) со страницы **Releases** на GitHub.
- **Запуск из исходного кода**: клонируйте репозиторий, установите зависимости Python и запустите `run.bat` или `python stormmultiicoconverter.py`.
- **Сборка локального дистрибутива**: для сборки автономного пакета используйте скрипт `build.bat` в корне репозитория.

## Благодарности

- **Программы и утилиты**: STORM MULTI-ICO CONVERTER и скрипты верификации порядка слоев ICO (`verify_ico_ascending.py`, `verify_append_order.py`, `verify_64base.py`).
- **Технологии и библиотеки**: Python, Pillow (PIL), SixLabors.ImageSharp, Google Skia.
- **Форматы и сервисы**: многослойные контейнеры Windows ICO и macOS ICNS, растровые и векторные форматы PNG, JPEG, SVG, WebP, BMP.
- **Дизайн-система и экосистема**: экосистема STORM SOFT и стандарт STORM HYPER VELVET 2.0.0.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

**Spezialisiertes Werkzeug zur Konvertierung von Grafiken in mehrschichtige Windows-ICO- und macOS-ICNS-Symbole.**

- Erzeugt mehrschichtige ICO- und ICNS-Dateien mit allen Standardgrößen von 16x16 bis 256x256 inklusive PNG-Kompression.
- Verarbeitet PNG, JPEG, SVG, WebP und BMP bei vollständiger Beibehaltung des Alphakanals.
- Hochwertige Skalierung kleiner Symbole durch Lanczos3- und Bicubic-Filter.
- Stapelverarbeitung für hunderte Bilder, Drag & Drop sowie Speicherung der Einstellungen in settings.json.

Laden Sie die ausführbare Datei aus den GitHub Releases herunter oder starten Sie run.bat bzw. stormmultiicoconverter.py mit Python.

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

**Specialized utility for converting graphics into multi-layer Windows ICO and macOS ICNS icons with alpha preservation.**

- Generates multi-layer ICO and ICNS files containing 16x16, 24x24, 32x32, 48x48, 64x64, 128x128, and 256x256 layers with PNG compression.
- Supports PNG, JPEG, SVG, WebP, and BMP inputs while preserving full alpha-channel transparency.
- Applies Lanczos3 and Bicubic resampling filters for crisp small icon sizes without artifacts.
- Includes batch conversion for hundreds of images, Drag & Drop workflow, and persistent configuration via settings.json.

Download the executable from GitHub Releases or run run.bat / stormmultiicoconverter.py from source with Python.

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

**Utilidad especializada para convertir gráficos en iconos multicapa Windows ICO y macOS ICNS con canal alfa.**

- Genera archivos ICO e ICNS multicapa con resoluciones estándar de 16x16 a 256x256 y compresión PNG en capas grandes.
- Admite entrada en PNG, JPEG, SVG, WebP y BMP conservando íntegramente el canal alfa.
- Escalado nítido de iconos pequeños mediante filtros Lanczos3 y Bicubic.
- Procesamiento por lotes para cientos de imágenes, compatibilidad con Drag & Drop y configuración en settings.json.

Descargue el ejecutable desde GitHub Releases o ejecute run.bat / stormmultiicoconverter.py con Python.

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

**Utilitaire dédié à la conversion d'images en icônes multicouches Windows ICO et macOS ICNS avec canal alpha.**

- Génère des icônes ICO et ICNS multicouches de 16x16 à 256x256 avec compression PNG pour les grandes tailles.
- Prend en charge PNG, JPEG, SVG, WebP et BMP tout en préservant la transparence du canal alpha.
- Redimensionnement de haute précision grâce aux filtres Lanczos3 et Bicubic pour des petites icônes nettes.
- Mode traitement par lots pour des centaines d'images, glisser-déposer et paramètres persistants dans settings.json.

Téléchargez l'exécutable depuis GitHub Releases ou lancez run.bat / stormmultiicoconverter.py avec Python.

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

**Utility dedicata alla conversione di immagini in icone multilivello Windows ICO e macOS ICNS.**

- Genera file ICO e ICNS multilivello con tutte le risoluzioni standard da 16x16 a 256x256 e compressione PNG.
- Supporta immagini PNG, JPEG, SVG, WebP e BMP mantenendo intatto il canale alfa.
- Filtri di ricampionamento Lanczos3 e Bicubic per garantire la massima nitidezza delle icone ridotte.
- Conversione batch per centinaia di immagini, supporto Drag & Drop e preferenze salvate in settings.json.

Scarica l'eseguibile dalla pagina GitHub Releases oppure avvia run.bat / stormmultiicoconverter.py con Python.

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

**Utilitário especializado para converter imagens em ícones multicamada Windows ICO e macOS ICNS.**

- Gera arquivos ICO e ICNS multicamada com tamanhos padrão de 16x16 a 256x256 e compressão PNG nas camadas maiores.
- Aceita arquivos PNG, JPEG, SVG, WebP e BMP preservando integralmente a transparência do canal alfa.
- Filtros Lanczos3 e Bicubic para manter a nitidez máxima em ícones pequenos.
- Modo em lote para centenas de imagens, suporte a Drag & Drop e configurações salvas em settings.json.

Baixe o executável na página Releases do GitHub ou execute run.bat / stormmultiicoconverter.py com Python.

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

**Tiện ích chuyên dụng chuyển đổi hình ảnh sang biểu tượng đa lớp Windows ICO và macOS ICNS.**

- Tự động tạo các lớp 16x16, 24x24, 32x32, 48x48, 64x64, 128x128 và 256x256 trong một tệp ICO/ICNS với nén PNG.
- Hỗ trợ đầu vào PNG, JPEG, SVG, WebP và BMP mà vẫn giữ nguyên kênh alpha trong suốt.
- Bộ lọc lấy mẫu lại Lanczos3 và Bicubic giúp biểu tượng kích thước nhỏ luôn sắc nét.
- Chuyển đổi hàng loạt hàng trăm hình ảnh, hỗ trợ kéo thả Drag & Drop và lưu cấu hình trong settings.json.

Tải tệp thực thi từ trang GitHub Releases hoặc chạy run.bat / stormmultiicoconverter.py bằng Python.

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

**Утыліта для канвертацыі графікі ў шматслойныя іконкі Windows ICO і macOS ICNS з захаваннем празрыстасці.**

- Аўтаматычная генерацыя слаёў 16x16, 24x24, 32x32, 48x48, 64x64, 128x128 і 256x256 у адным файле ICO і ICNS.
- Імпарт фарматаў PNG, JPEG, SVG, WebP і BMP з поўным захаваннем альфа-канала і PNG-сцісканнем буйных слаёў.
- Высокая выразнасць дробных памераў дзякуючы фільтрам маштабавання Lanczos3 і Bicubic.
- Пакетны рэжым для сотняў выяваў, падтрымка Drag & Drop і захаванне параметраў у settings.json.

Спампуйце выканальны файл са старонкі Releases на GitHub або запусціце run.bat / stormmultiicoconverter.py.

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

**Специализированная утилита для конвертации графики в многослойные иконки Windows ICO и macOS ICNS.**

- Автоматическая генерация слоев 16x16, 24x24, 32x32, 48x48, 64x64, 128x128 и 256x256 в одном файле ICO/ICNS с PNG-сжатием.
- Импорт PNG, JPEG, SVG, WebP и BMP с полным сохранением альфа-канала прозрачности.
- Качественное масштабирование с фильтрами Lanczos3 и Bicubic для максимальной четкости мелких иконок.
- Пакетный режим для сотен изображений, поддержка Drag & Drop и хранение конфигурации в settings.json.

Скачайте исполняемый файл со страницы Releases на GitHub или запустите run.bat / stormmultiicoconverter.py через Python.

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

**Утиліта для конвертації графічних файлів у багатошарові іконки Windows ICO та macOS ICNS.**

- Автоматична генерація шарів 16x16, 24x24, 32x32, 48x48, 64x64, 128x128 та 256x256 в одному файлі ICO/ICNS із PNG-стисненням.
- Підтримка вхідних форматів PNG, JPEG, SVG, WebP та BMP зі збереженням альфа-каналу прозорості.
- Якісне масштабування з фільтрами Lanczos3 і Bicubic для максимальної чіткості дрібних іконок.
- Пакетний режим для сотень зображень, Drag & Drop і збереження налаштувань у settings.json.

Завантажте виконуваний файл зі сторінки Releases на GitHub або запустіть run.bat / stormmultiicoconverter.py через Python.

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

**تصاویر کو الفا شفافیت کے ساتھ ملٹی لیئر Windows ICO اور macOS ICNS آئیکنز میں بدلنے والی خصوصی افادیت۔**

- ایک ہی فائل میں 16x16 سے 256x256 تک تمام معیاری سائز کے ملٹی لیئر ICO اور ICNS آئیکنز خودکار طور پر تیار کرتا ہے۔
- الفا چینل شفافیت کو برقرار رکھتے ہوئے PNG، JPEG، SVG، WebP اور BMP فارمیٹس کی معاونت کرتا ہے۔
- چھوٹے آئیکنز کی واضح تفصیل کے لیے Lanczos3 اور Bicubic فلٹرز اور بڑی تہوں کے لیے PNG کمپریشن۔
- سینکڑوں تصاویر کے لیے بیچ کنورژن، Drag & Drop اور settings.json میں ترتیبات محفوظ کرنے کی سہولت۔

GitHub Releases سے ایگزیکیوٹیبل فائل ڈاؤن لوڈ کریں یا Python کے ساتھ run.bat / stormmultiicoconverter.py چلائیں۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

**أداة متخصصة لتحويل الصور إلى أيقونات Windows ICO و macOS ICNS متعددة الطبقات بجودة عالية.**

- إنشاء أيقونات ICO و ICNS متعددة الطبقات بأحجام قياسية من 16x16 إلى 256x256 في ملف واحد.
- دعم صيغ PNG و JPEG و SVG و WebP و BMP مع الحفاظ الكامل على قناة الشفافية ألفا.
- ضغط PNG للطبقات الكبيرة وتكبير وتصغير عالي الدقة باستخدام مرشحات Lanczos3 و Bicubic.
- معالجة دفعية سريعة لمئات الصور مع دعم السحب والإفلات وإعدادات محفوظة في settings.json.

قم بتنزيل ملف التشغيل من صفحة Releases أو شغّل run.bat / stormmultiicoconverter.py عبر Python.

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

**उच्च गुणवत्ता वाली स्केलिंग और अल्फा चैनल के साथ Windows ICO और macOS ICNS आइकन बनाने का विशेष टूल।**

- एक ही फ़ाइल में 16x16 से 256x256 तक सभी मानक आकारों की मल्टी-लेयर ICO और ICNS आइकन परतें स्वतः तैयार करता है।
- अल्फा चैनल पारदर्शिता को सुरक्षित रखते हुए PNG, JPEG, SVG, WebP और BMP इनपुट का समर्थन करता है।
- छोटे आइकन की स्पष्टता के लिए Lanczos3 और Bicubic रीसैंपलिंग फ़िल्टर तथा बड़ी परतों के लिए PNG संपीड़न।
- सैकड़ों छवियों के लिए बैच रूपांतरण, Drag & Drop और settings.json में सेटिंग्स सहेजने की सुविधा।

GitHub Releases से निष्पादन योग्य फ़ाइल डाउनलोड करें या Python के साथ run.bat / stormmultiicoconverter.py चलाएं।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

**উচ্চ মানের ফিল্টারিং ও আলফা চ্যানেলসহ Windows ICO এবং macOS ICNS মাল্টি-লেয়ার আইকন কনভার্টার।**

- একটি ফাইলেই 16x16 থেকে 256x256 পর্যন্ত সব স্ট্যান্ডার্ড স্তরের ICO ও ICNS আইকন স্বয়ংক্রিয়ভাবে তৈরি করে।
- আলফা চ্যানেল অক্ষুণ্ণ রেখে PNG, JPEG, SVG, WebP এবং BMP ফরম্যাট ইনপুট হিসেবে সমর্থন করে।
- ছোট আইকনের স্পষ্টতার জন্য Lanczos3 ও Bicubic ফিল্টারিং এবং বড় স্তরে PNG কম্প্রেশন ব্যবহার করে।
- ব্যাচ প্রসেসিং, Drag & Drop এবং settings.json ফাইলে কাস্টম কনফিগারেশন সংরক্ষণের সুবিধা।

GitHub Releases থেকে এক্সিকিউটেবল ফাইল ডাউনলোড করুন অথবা Python দিয়ে run.bat / stormmultiicoconverter.py চালান।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

**画像を透過情報付きでマルチレイヤーの Windows ICO および macOS ICNS アイコンへ変換する専用ユーティリティです。**

- 16x16 から 256x256 までの標準サイズを含むマルチレイヤー ICO・ICNS ファイルを自動生成します。
- アルファチャンネルの透過情報を保持したまま PNG・JPEG・SVG・WebP・BMP 入力に対応します。
- Lanczos3 と Bicubic フィルタにより縮小アイコンでも高い鮮明さを維持し、大サイズには PNG 圧縮を適用します。
- 数百枚の画像をまとめて処理するバッチモード、ドラッグ&ドロップ、settings.json での設定保存を備えています。

GitHub Releases から実行ファイルをダウンロードするか、Python 環境で run.bat または stormmultiicoconverter.py を実行してください。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

**将图像高质量转换为多图层 Windows ICO 与 macOS ICNS 图标的专用工具。**

- 在一个 ICO 或 ICNS 文件中自动生成 16x16 至 256x256 全部标准尺寸图层并支持大图层 PNG 压缩。
- 支持 PNG、JPEG、SVG、WebP 和 BMP 输入，完整保留 Alpha 透明通道。
- 采用 Lanczos3 与 Bicubic 缩放滤镜，确保小尺寸图标清晰锐利。
- 支持数百张图片批量转换、拖放操作以及通过 settings.json 持久化配置。

从 GitHub Releases 下载可执行文件，或使用 Python 运行 run.bat / stormmultiicoconverter.py。

</div>

</details>
