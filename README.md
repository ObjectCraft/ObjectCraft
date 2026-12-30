<p align="center"><img src="images/banner.png" alt="ObjectCraft — своя студия и свой компилятор"></p>

<h3 align="center"><a href="https://objectcraft.github.io/ObjectCraft/">⬇ Скачать последнюю версию</a> &nbsp;·&nbsp; <a href="https://t.me/ObjectCraft_Oc">💬 Группа в Telegram</a></h3>

<p align="center">Windows 10 или 11, 64-bit · около 110 МБ · установка не нужна · бесплатно</p>

<p align="center">
<a href="https://github.com/ObjectCraft/ObjectCraft/releases/latest"><img alt="Последняя версия" src="https://img.shields.io/github/v/release/ObjectCraft/ObjectCraft?label=%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F&color=2358dc"></a>
<img alt="Windows 10/11 x64" src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4">
<img alt="Язык Object Pascal" src="https://img.shields.io/badge/%D1%8F%D0%B7%D1%8B%D0%BA-Object%20Pascal-E3F171">
<a href="https://t.me/ObjectCraft_Oc"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-ObjectCraft__Oc-26A5E4?logo=telegram&logoColor=white"></a>
</p>

<p align="center"><a href="#english">English below ↓</a></p>

**Своя студия, свой компилятор и свои библиотеки для программ на Паскале (Object Pascal) — всё в одной папке.** Распаковали, открыли, нажали F9 — программа собрана и запущена. Ничего не надо ставить и настраивать, интернет для работы не нужен.

![Студия: форма, свойства и палитра компонентов](images/studio-form.png)

## Почему ObjectCraft

- **Работает сразу.** Один архив, одна папка. Не нужны установщик, учётная запись и права администратора.
- **Всё своё.** Компилятор написан на собственном языке и собирает сам себя. Готовый exe он делает сам, без посторонних программ.
- **От окна с кнопкой до загрузчика.** На одном языке пишутся оконные программы, серверы, библиотеки DLL, драйверы ядра Windows и программы UEFI, которые запускаются до Windows.
- **Понятные ошибки.** Компилятор объясняет ошибку по-русски: файл, строка и подсказка, что исправить.
- **Библиотеки с исходниками.** Всё, что вы подключаете, можно открыть и прочитать.
- **Бесплатно для любых целей.** Программы, которые вы сделали, — ваши: их можно раздавать и продавать.

## Что внутри

### Студия

- Редактор кода с подсветкой, подсказками по мере набора, списком членов после точки и подсказкой параметров.
- Конструктор форм: компоненты кладутся мышью, свойства и события — в инспекторе.
- Отладчик: остановка на строке, значения переменных, цепочка вызовов, команды процессора.
- Листинг ассемблера: видно, в какие команды превратилась каждая строка.
- Редактор ресурсов и диалогов, редактор байтов (HEX) для файлов и дисков.
- История правок, автосохранение и восстановление после сбоя.
- Светлая и тёмная темы, своя мастерская стилей для окон ваших программ.
- ИИ-помощник: видит проект, правит код на глазах, кладёт компоненты на форму, собирает и отлаживает.
- Каталог дополнительных компонентов: ставятся и обновляются прямо из студии.

![Редактор кода](images/studio-code.png)

### Компилятор

- Собирает программу в обычный exe или DLL для Windows x64 одной командой: `occ Hello.oc`.
- Оптимизирует: распределяет переменные по регистрам, сворачивает постоянные, встраивает короткие функции, выбрасывает из exe неиспользуемый код.
- Кэш модулей: повторная сборка занимает секунды.
- При падении программа печатает цепочку вызовов с файлами и строками.
- Поиск утечек памяти: в конце работы — список неосвобождённых блоков и мест, где они созданы.
- Замеры скорости частей программы.

### Язык

Классы, интерфейсы, обобщения, безымянные функции, записи с операторами, исключения, RTTI — и свои дополнения, которые работают сразу, без ключей:

```pascal
program Taste;
{$APPTYPE CONSOLE}

uses
  Oc.Sys, Oc.Classes;

function Kind(const Cmd: string): string;
begin
  case Cmd of                       // case по строкам
    'start', 'run': Result := 'пуск';
    'stop':         Result := 'стоп';
  else
    Result := '?';
  end;
end;

function Bits(X: UInt64): UInt64;   // встроенный ассемблер x64
asm
  popcnt rax, rcx
end;

var
  Name: string;
  Total: Double;
begin
  Name := 'Анна';
  Total := 1234.5;
  Writeln($'Привет, {Name}! Итого: {Total:0.00}');   // подстановка в строку
  using List := TStringList.Create do                 // объект освободится сам
  begin
    List.Add(Kind('run'));
    Total += List.Count;                              // += как в других языках
    Writeln($'{List[0]}: {Total:0.0}, единичных бит в 255: {Bits(255)}');
  end;
end.
```

Ещё есть `case` по классам и `case`-выражение, короткие функции `=>`, функции с несколькими результатами, типы «значение или пусто» (`Integer?`) с безопасной точкой `?.`, битовые поля, длинные целые и векторные типы. Файлы программ — `.oc`.

### Библиотеки

| | |
|---|---|
| **Окна** | кнопки, списки, таблицы, деревья, меню, прикрепляемые панели, темы, браузер в программе |
| **Графика** | графики и индикаторы, живая графика на видеокарте (шейдеры), SVG |
| **Документы** | отчёты и печать, PDF из кода, книги Excel без Excel, документы Word по шаблону, CSV, штрихкоды и QR-коды |
| **Данные** | SQLite, JSON, коллекции, архивы ZIP, шифрование |
| **Сеть** | HTTP-клиент и веб-сервер, WebSocket, запросы к API, вход через Google, Яндекс и VK, почта, FTP, SSH |
| **Железо и датчики** | COM-порт, MQTT и умный дом, датчик положения (IMU) и фильтры сигналов, звук |
| **Система** | задачи и потоки, журнал, значок у часов, уведомления, горячие клавиши, слежение за папкой |

### Примеры и справка

- **64 готовых примера** с исходниками: откройте любой и нажмите F9. Несколько лежат прямо здесь, в папке [examples](examples).
- **Справка на русском** открывается из студии: руководство из 92 глав и справочник по всем библиотекам. F1 — справка по слову под курсором.

## Что можно сделать

Все эти программы лежат в комплекте вместе с исходниками.

| | |
|---|---|
| ![Графики](images/charts.png)<br>Графики и диаграммы | ![Отчёты](images/report.png)<br>Отчёты, печать и PDF |
| ![Шейдеры](images/shaders.png)<br>Живая графика на видеокарте | ![Датчики](images/sensors.png)<br>Панель датчиков умного дома |

## Ближе к железу

ObjectCraft годится не только для обычных программ.

- **Встроенный ассемблер x64.** Знает все обычные команды, сопроцессор, MMX, SSE–SSE4.2, AES, SHA, а также AVX, AVX2, AVX-512, AVX10.2, AMX и APX, команды нулевого кольца, VMX и SVM. Есть дальние переходы и вызовы: `jmp far`, `call far`, `retf`.
- **Программы без системной библиотеки.** Только вызовы Windows (WinAPI и Native API), exe от 1 КБ.
- **Драйверы ядра Windows.** Файл `.sys` на модулях `Wdk`: `DriverEntry`, запросы ввода-вывода, `DbgPrint`.
- **Программы UEFI.** Файл `.efi`, который прошивка запускает до Windows: загрузчики, утилиты, рисование на экране. Проверяется в эмуляторе QEMU или на настоящем компьютере. Пример — [examples/UefiHello](examples/UefiHello).
- **Векторные типы и SIMD** прямо в языке и в библиотеке `Oc.Math.Simd`.

## Первая программа

1. Скачайте архив и распакуйте его в папку, где у вас есть право записи, например `C:\ObjectCraft`.
2. Запустите `ObjectCraft Studio.exe`.
3. Выберите **Файл → Новое → Приложение…**, положите кнопку на форму и щёлкните по ней дважды.
4. Впишите действие и нажмите **F9**.

Можно и без студии. Сохраните текст в файл `Hello.oc`:

```pascal
program Hello;
{$APPTYPE CONSOLE}

var
  I: Integer;
begin
  for I := 1 to 5 do
    Writeln(I, ' в квадрате = ', I * I);
end.
```

и соберите его командой `occ Hello.oc`. Рядом появится готовый `Hello.exe`.

## Если Windows предупреждает при запуске

При первом запуске может появиться синее окно «Система Windows защитила ваш компьютер». Так Windows встречает новые программы без платной подписи издателя. Если вы скачали архив с этой страницы, нажмите **Подробнее → Выполнить в любом случае**.

## Обновления

Студия раз в день проверяет, не вышла ли новая версия, и спрашивает, ставить ли её. Без вашего согласия ничего не меняется.

- Проверить самому: **Справка → Проверить обновления…**
- Вернуть прежнюю версию: **Справка → Вернуть прежнюю версию…**
- Новые компоненты: **Компоненты → Проверить обновления…**

Каждое обновление подписано. Если файл подменили или он скачался с ошибкой, студия его не поставит.

## Помощь и новости

Подписывайтесь на [группу ObjectCraft в Telegram](https://t.me/ObjectCraft_Oc): там новости, ответы на вопросы и техподдержка.
Вопросы, идеи и свои программы можно обсудить и здесь, в [обсуждениях](https://github.com/ObjectCraft/ObjectCraft/discussions).

⭐ Нравится ObjectCraft? Поставьте звезду этой странице вверху справа: так проект проще найти другим.

## Нашли ошибку?

[Напишите нам](https://github.com/ObjectCraft/ObjectCraft/issues/new/choose): что делали, что получилось и что ожидали. Снимок окна очень помогает. Можно и в [группе](https://t.me/ObjectCraft_Oc).

## Условия

ObjectCraft бесплатен для всех: дома, в учёбе и на работе. **Программы, которые вы сделали, — ваши: их можно раздавать и продавать.** Исходники библиотек и примеров лежат в комплекте, исходники студии и компилятора закрыты.

Полный текст — [LICENSE.md](LICENSE.md). Чужой код внутри и его лицензии — [THIRD-PARTY.md](THIRD-PARTY.md).

---

## English

**ObjectCraft** is a free, all-in-one Object Pascal IDE and native compiler for Windows x64. Unzip, open, press F9 — your program is built and running. No installation, no account, no internet connection needed.

### Why ObjectCraft

- **Works out of the box.** One archive, one folder. No installer, no administrator rights.
- **Self-hosting compiler.** The compiler is written in its own language and builds itself. It produces Windows executables and DLLs directly — no external linker or toolchain.
- **From a button on a form to a boot loader.** GUI apps, servers, DLLs, Windows kernel drivers and UEFI programs — all in one language.
- **Free for any use, including commercial.** The programs you build are yours.

### What is inside

- **Visual studio.** Code editor with completion and parameter hints, form designer, object inspector, component palette, debugger with CPU view, assembly listing, resource and HEX editors, edit history, themes, an AI assistant and a component catalogue with updates.
- **Object Pascal and more.** Classes, interfaces, generics, anonymous methods, records with operators, exceptions, RTTI — plus extensions: string interpolation, `using` for automatic cleanup, `case` on strings and classes, arrow functions, multiple results, nullable types with `?.`, bit fields, SIMD vector types.
- **Optimizing code generator.** Register allocation, constant folding, automatic inlining of small functions, unused code removed from the executable. Module cache for fast rebuilds.
- **Diagnostics.** Call stack with files and lines on a crash, memory leak report, profiling.
- **Libraries with source code.** UI and charts, reports and PDF, Excel and Word documents, SQLite, JSON, HTTP client and web server, WebSocket, MQTT, mail, FTP, SSH, OAuth sign-in, cryptography, ZIP, audio, serial port, GPU shaders.
- **64 ready-made examples** with source code.

### Close to the metal

- **Built-in x64 assembler**: all regular instructions, x87, MMX, SSE–SSE4.2, AES, SHA, AVX, AVX2, AVX-512, AVX10.2, AMX and APX, ring-0, VMX and SVM instructions, far jumps and calls.
- **Bare programs** without the runtime library: WinAPI and Native API only, executables from 1 KB.
- **Windows kernel drivers** (`.sys`) on the `Wdk` units.
- **UEFI programs** (`.efi`) that run before the operating system boots — see [examples/UefiHello](examples/UefiHello).

The studio interface and documentation are in Russian. Libraries and examples ship with source code; the studio and the compiler are closed-source.

**[⬇ Download the latest version](https://objectcraft.github.io/ObjectCraft/)** · [Code examples](examples) · [Discussions](https://github.com/ObjectCraft/ObjectCraft/discussions) · [Telegram](https://t.me/ObjectCraft_Oc)

⭐ If you like the project, please star it — it helps others find it.
