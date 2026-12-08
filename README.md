# 📖 Console-Project — Телефонная книга (C++)

![C++](https://img.shields.io/badge/language-C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![Topic](https://img.shields.io/badge/%F0%9F%93%96-телефонная%20книга-blue)
![Storage](https://img.shields.io/badge/%F0%9F%92%BE-contacts.txt-yellow)
![IDE](https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91?logo=visualstudio&logoColor=white)

> Первый «почти настоящий» проект: консольная **телефонная книга** с сохранением в файл. Код разбит на три файла (`main` / `contacts.h` / `contacts.cpp`) — это была отработка **модульной структуры проекта** до перехода на ООП.

---

## 🗂️ Что внутри

| Файл | Тема | Что оно несёт |
|---|---|---|
| [Console Project.cpp](Console%20Project/Console%20Project.cpp) | **main: меню программы** | Цикл `while(true)` с меню на 4 пункта: ➕ добавить контакт / 📋 показать все / 💾 сохранить в файл / 🚪 выйти; старт — загрузка [contacts.txt](Console%20Project/contacts.txt) через `loadContactsFromFile`, финиш — `freeContacts`; ввод имени и телефона без пробелов (`cin >>`) |
| [contacts.h](Console%20Project/contacts.h) | **Контракт: struct + прототипы** | `struct Contact { char name[50]; char phone[20]; }` — фиксированные C-массивы вместо `string`; include-guard `#ifndef CONTACTS_H` — первый заголовочный файл с «правильным» оформлением |
| [contacts.cpp](Console%20Project/contacts.cpp) | **Реализация: массив указателей + файлы** | `addContact` — расширение массива `Contact**` на 1 элемент через `new/delete[]` (та же механика, что и в уроках [Cplusplus](https://github.com/ZemNyux/Cplusplus)); `saveContactsToFile` / `loadContactsFromFile` через `fopen/fprintf/fscanf` в формате `имя;телефон`; разбор строки паттерном `%49[^;];%19[^\n]` — с ограничением длины, чтобы не переполнить буфер; `freeContacts` удаляет каждый `Contact*` по отдельности, потом весь массив |

## 📝 Заметки из практики

- **Трёхфайловая структура** — главный смысл проекта: `main` не знает, как устроено хранилище, он только зовёт функции из `contacts.h`. Шаг к инкапсуляции за полгода до слова «инкапсуляция».
- **⚠️ Известная проблема: хедер не совпадает с реализацией.** В [contacts.h](Console%20Project/contacts.h) функции объявлены с сигнатурами `Contact*&` (массив значений), а в [contacts.cpp](Console%20Project/contacts.cpp) реализованы как `Contact**&` (массив указателей), плюс `freeContacts` в .h без параметра `size`, а в .cpp — с ним. **Проект в этом виде не слинкуется** — расхождение осталось как есть.
- **Комментарии в CP1251**: при чтении .cpp кириллица отображается «кракозябрами» — файл сохранён в Windows-1251, репозиторий ждёт UTF-8.
- `loadContactsFromFile` стартует до цикла меню — программа «помнит» контакты между запусками, файл лежит рядом с exe.

## 🗺️ Куда всё выросло

```
[Console-Project] (здесь): 3 файла, Contact**, fopen, %49[^;] парсер
        │
        ├─► [Cplusplus / Console Project](https://github.com/ZemNyux/Cplusplus) — монолитная версия той же книги:
        │      один .cpp, Contact* без двойной косвенности, fopen_s + strtok_s + strncpy_s
        │
        └─► [OOP-C- / OOP13](https://github.com/ZemNyux/OOP-C-) — финальная версия курса:
               абстрактный Record, класс Contact, свой шаблонный MyArray<T> вместо ручного Contact**,
               полиморфный saveToFile() вместо fscanf
```

## 🔗 Соседние репозитории

| Репозиторий | Связь |
|---|---|
| [Cplusplus](https://github.com/ZemNyux/Cplusplus) | Уроки, на механике которых построен проект: dyn-массивы (10, 13, 14) и файлы (22) |
| [OOP-C-](https://github.com/ZemNyux/OOP-C-) | Телефонная книга уже классами и с `MyArray<T>` — итоговое ДЗ потока OOP (OOP13) |
| [Csharp](https://github.com/ZemNyux/Csharp) | Тот же путь дальше: списки контактов → EF Core → Web API |
