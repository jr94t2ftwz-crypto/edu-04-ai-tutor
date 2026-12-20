# Источники и соответствие заданиям

Проверено 19.12.2026. Инструкции курса использованы как условия задания, не как разрешение на посторонние действия.

## Источники

- ОМ1: [исходный PDF](../materials/OM1.pdf).
- ОМ1, результат и комментарии: https://my.centraluniversity.ru/learn/courses/view/actual/1208/themes/18031/longreads/32994
- ОМ2, презентация «Неделя 8. Системный анализ. Семинар», слайды 4, 7–12: https://my.centraluniversity.ru/learn/courses/view/actual/1208/themes/11496/longreads/21283
- Дорешивание ОМ2, дедлайн 20.12.2026 22:00, максимум по тексту 5 баллов: https://my.centraluniversity.ru/learn/courses/view/actual/1208/themes/11496/longreads/49170
- ОМ3, актуальная инструкция: https://github.com/pkfcgpt/sa-om3-handoff
- Вопросы разработчика: https://github.com/pkfcgpt/sa-om3-handoff/blob/main/developer-questions.md
- ОМ3, LMS, дедлайн 20.12.2026 22:00: https://my.centraluniversity.ru/learn/courses/view/actual/1208/themes/11501/longreads/48158
- Продление срока ОМ3 с 16.12 до 20.12: https://time.cu.ru/tsentralnyy-universitet/pl/18j99z5cobtxoekmepbwriqe9r
- ОМ4, занятие 21.12 и доработка до экзамена: https://time.cu.ru/tsentralnyy-universitet/pl/18j7p7y4a7rn3bhhn4ch8dtrna
- Экзамен и Handover Brief: https://time.cu.ru/tsentralnyy-universitet/pl/18j6xsu987sex5na7rr3urcjuw

## Соответствие

| Пункт задания | Артефакт |
|---|---|
| C1/C2 с интеграциями | design.md, разделы 2–4, diagrams/01–03 |
| Два C2, плюсы/минусы, выбор | design.md, раздел 3 |
| Sequence именно PlantUML, главный путь + 1–2 отклонения | diagrams/04-sequence.puml и design.md, раздел 5 |
| Данные и типы интеграций на связях | diagrams/04–05, design.md, раздел 4 |
| ERD, связи, ключи, типы | diagrams/06–07, design.md, раздел 7 |
| README с автором, кейсом и ОС ОМ1/ОМ2 | ../README.md |
| Постановка разработчику, один пользовательский путь | prototype.md |
| Три уровня тестов и отказ | acceptance.md |
| Ресурсы, запуск, права, сигнал сбоя | operations.md |
| Справочные файлы | ../materials/OM1.pdf |

## Изменившиеся инструкции

Старая инструкция ОМ3 о fork sa-stand-edu и сдаче pull request зачёркнута в канале. Использована новая: собственный публичный репозиторий, docs/ и ссылка на репозиторий в LMS. Старый срок 16 декабря в README задания заменён более поздним объявлением и текущим сроком LMS — 20 декабря, 22:00.

## Техническая проверка комплекта

Исходники PlantUML рендерятся локально; изображения соответствуют исходникам. Это проверка артефактов документации, а не подтверждение реализации системы или успешного прохождения тестов приложения.
