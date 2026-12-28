<p align="center"><img src="images/banner.png" alt="ObjectCraft — своя студия и свой компилятор"></p>

<h3 align="center"><a href="https://objectcraft.github.io/ObjectCraft/">⬇ Скачать последнюю версию</a> &nbsp;·&nbsp; <a href="https://t.me/ObjectCraft_Oc">💬 Группа в Telegram</a></h3>

<p align="center">Windows 10 или 11, 64-bit · около 110 МБ · установка не нужна · бесплатно</p>

<p align="center">
<a href="https://github.com/ObjectCraft/ObjectCraft/releases/latest"><img alt="Последняя версия" src="https://img.shields.io/github/v/release/ObjectCraft/ObjectCraft?label=%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F&color=2358dc"></a>
<img alt="Windows 10/11 x64" src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4">
<img alt="Язык Pascal" src="https://img.shields.io/badge/%D1%8F%D0%B7%D1%8B%D0%BA-Pascal-E3F171">
<a href="https://t.me/ObjectCraft_Oc"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-ObjectCraft__Oc-26A5E4?logo=telegram&logoColor=white"></a>
</p>

<p align="center"><a href="#english">English below ↓</a></p>

**Студия, компилятор и библиотеки для программ под Windows, всё в одной папке.** Распаковали, открыли, нажали F9 — программа собрана и запущена. Интернет для работы не нужен.

![Студия: форма, свойства и палитра компонентов](images/studio-form.png)

## Что внутри

- **Студия.** Редактор кода, конструктор форм, свойства, палитра компонентов и отладчик в одном окне.
- **Свой компилятор.** Собирает программу в обычный exe. Ошибки объясняет по-русски, с файлом и строкой.
- **Библиотеки с исходниками.** Окна, таблицы, графики, отчёты и PDF, базы данных, интернет и почта, шифрование, архивы, звук, датчики.
- **64 готовых примера.** Откройте любой и нажмите F9.
- **Документация на русском.** Открывается из студии, F1 — справка по слову под курсором.

Язык — Паскаль со своими дополнениями. Файлы программ — `.oc`. Несколько примеров можно посмотреть прямо здесь, в папке [examples](examples).

![Редактор кода](images/studio-code.png)

## Что можно сделать

Все эти программы лежат в комплекте вместе с исходниками.

| | |
|---|---|
| ![Графики](images/charts.png)<br>Графики и диаграммы | ![Отчёты](images/report.png)<br>Отчёты, печать и PDF |
| ![Шейдеры](images/shaders.png)<br>Живая графика на видеокарте | ![Датчики](images/sensors.png)<br>Панель датчиков умного дома |

Ещё можно делать программы для командной строки, библиотеки DLL, свои компоненты и даже программы UEFI, которые запускаются до Windows.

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

**ObjectCraft** is a free, all-in-one Pascal IDE and native compiler for Windows x64. Unzip, open, press F9 — your program is built and running. No installation, no internet connection needed.

- **Self-hosting compiler.** The compiler is written in its own language and builds itself. It produces Windows executables and DLLs directly — no external linker or toolchain.
- **Object Pascal and more.** Classes, interfaces, generics, anonymous methods, records with operators, exceptions, RTTI, inline x64 assembler — plus extensions: string interpolation, `using` for automatic cleanup, `case` on strings, nullable types with `?.`, bit fields, SIMD vector types.
- **Optimizing code generator.** Register allocation, constant folding, automatic inlining of small functions, unused code removed from the executable.
- **Visual studio.** Code editor, form designer, object inspector, component palette, debugger and a component store with updates.
- **Libraries with source code.** UI and charts, reports and PDF, SQLite, HTTP, WebSocket, MQTT, mail, FTP, SSH, cryptography, ZIP, audio, GPU shaders.
- **Beyond Windows apps.** Console programs, DLLs, your own components and even UEFI programs that run before the operating system boots.

The studio interface and documentation are in Russian. ObjectCraft is freeware for any use, including commercial; the programs you build are yours. Libraries and examples ship with source code; the studio and the compiler are closed-source.

**[⬇ Download the latest version](https://objectcraft.github.io/ObjectCraft/)** · [Code examples](examples) · [Discussions](https://github.com/ObjectCraft/ObjectCraft/discussions) · [Telegram](https://t.me/ObjectCraft_Oc)

⭐ If you like the project, please star it — it helps others find it.
