Класс подсистемы [Планировщик заданий](https://github.com/apostoldevel/process-TaskScheduler).

## API

```http request
POST /api/v1/job/[ type | method | count | set | get | list ]
```
[Общие конечные точки](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BE%D0%BD%D0%B5%D1%87%D0%BD%D1%8B%D0%B5-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D0%BE%D0%B2)

### Параметры запроса

* Параметры запроса для действия [_установить_](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BE%D0%BD%D0%B5%D1%87%D0%BD%D1%8B%D0%B5-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D0%BE%D0%B2#%D0%94%D0%B5%D0%B9%D1%81%D1%82%D0%B2%D0%B8%D0%B5-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%B8%D1%82%D1%8C).

Имя | Тип | Значение | Описание
------------ | ------------ | ------------ |------------
id | NUMERIC |  | **Обязательный** для действия _изменить_. Идентификатор объекта.
parent | NUMERIC |  | **Необязательный**. Идентификатор объекта родителя.
type | STRING |  | **Обязательный**. Код типа.
scheduler | NUMERIC |  | **Обязательный**. Планировщик.
program | NUMERIC |  | **Обязательный**. Программа.
dateRun | TIMESTAMP |  | **Необязательный**. Дата запуска.
code | STRING |  | **Необязательный**. Код.
label | STRING |  | **Необязательный**. Метка.
description | STRING |  | **Необязательный**. Описание.

### Формат ответа

Поле | Тип | Описание
------------ | ------------ | ------------
scheduler | NUMERIC | Идентификатор планировщика.
schedulercode | STRING | Код планировщика.
schedulername | STRING | Наименование планировщика.
datestart | TIMESTAMP | Дата старта.
datestop | TIMESTAMP | Дата остановки.
period | INTERVAL | Период для повторяющихся задач.
daterun | TIMESTAMP | Дата запуска.
program | NUMERIC | Идентификатор программы.
programcode | STRING | Код программы.
programname | STRING | Наименование программы.
