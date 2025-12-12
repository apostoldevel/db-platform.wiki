**[PostgreSQL Framework for backend development](https://github.com/apostoldevel/db-platform)** 

Программная платформа (фреймворк), построенная на основе PostgreSQL, для разработки серверной части автоматизированных информационных систем.

* Конечным продуктом платформы является готовая к эксплуатации серверная (backend) часть АИС.

* Программная платформа подходит для веб-приложений (Single Page Application, [SPA](https://ru.wikipedia.org/wiki/%D0%9E%D0%B4%D0%BD%D0%BE%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%87%D0%BD%D0%BE%D0%B5_%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5)) и мобильных приложений.

REST API серверной части описано с помощью [спецификации OpenAPI](https://github.com/OAI/OpenAPI-Specification) и доступно через [Swagger UI](https://github.com/swagger-api/swagger-ui).

Примеры:
 - [OCPP CSS API](https://ocpp-css.com/docs/)

Опционально серверная часть может быть предоставлена с модулем администрирования в виде веб-приложения.

# Описание

**Введение**

* [**Система**](https://github.com/apostoldevel/db-platform/wiki/%D0%A1%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0)
* [**Серверное приложение**](https://github.com/apostoldevel/db-platform/wiki/%D0%A1%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%BD%D0%BE%D0%B5-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5)
* [**Архитектура**](https://github.com/apostoldevel/db-platform/wiki/%D0%90%D1%80%D1%85%D0%B8%D1%82%D0%B5%D0%BA%D1%82%D1%83%D1%80%D0%B0)
* [**Документооборот**](https://github.com/apostoldevel/db-platform/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%BE%D0%BE%D0%B1%D0%BE%D1%80%D0%BE%D1%82)
* [**Отчёты**](https://github.com/apostoldevel/db-platform/wiki/%D0%9E%D1%82%D1%87%D1%91%D1%82%D1%8B)

**Общее**

* [**Знакомство с API**](https://github.com/apostoldevel/db-platform/wiki/%D0%97%D0%BD%D0%B0%D0%BA%D0%BE%D0%BC%D1%81%D1%82%D0%B2%D0%BE-%D1%81-API)
* [**Доступ к API**](https://github.com/apostoldevel/db-platform/wiki/%D0%94%D0%BE%D1%81%D1%82%D1%83%D0%BF-%D0%BA-API)
* [**Динамический метод**](https://github.com/apostoldevel/db-platform/wiki/%D0%94%D0%B8%D0%BD%D0%B0%D0%BC%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D0%B9-%D0%BC%D0%B5%D1%82%D0%BE%D0%B4)
* [**Параметры запроса для списка**](https://github.com/apostoldevel/db-platform/wiki/%D0%9F%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B-%D0%B7%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D0%B0-%D0%B4%D0%BB%D1%8F-%D1%81%D0%BF%D0%B8%D1%81%D0%BA%D0%B0)

**API**
* [**Подключение**](https://github.com/apostoldevel/db-platform/wiki/%D0%9F%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5)
* [**Регистрация**](https://github.com/apostoldevel/db-platform/wiki/%D0%A0%D0%B5%D0%B3%D0%B8%D1%81%D1%82%D1%80%D0%B0%D1%86%D0%B8%D1%8F)
* [**Авторизация**](https://github.com/apostoldevel/db-platform/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F-(OAuth-2.0))
* [**Вход в систему**](https://github.com/apostoldevel/db-platform/wiki/%D0%92%D1%85%D0%BE%D0%B4-%D0%B2-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%83)
* [**Выход из системы**](https://github.com/apostoldevel/db-platform/wiki/%D0%92%D1%8B%D1%85%D0%BE%D0%B4-%D0%B8%D0%B7-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%8B)
* [**Журнал событий**](https://github.com/apostoldevel/db-platform/wiki/%D0%96%D1%83%D1%80%D0%BD%D0%B0%D0%BB-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9)
* [**Восстановление пароля**](https://github.com/apostoldevel/db-platform/wiki/%D0%92%D0%BE%D1%81%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D0%B0%D1%80%D0%BE%D0%BB%D1%8F)
* [**Текущие параметры**](https://github.com/apostoldevel/db-platform/wiki/%D0%A2%D0%B5%D0%BA%D1%83%D1%89%D0%B8%D0%B5-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B)
* [**Сессия**](https://github.com/apostoldevel/db-platform/wiki/%D0%A1%D0%B5%D1%81%D1%81%D0%B8%D1%8F)
* [**Локализация**](https://github.com/apostoldevel/db-platform/wiki/%D0%9B%D0%BE%D0%BA%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)
* [**Извещение**](https://github.com/apostoldevel/db-platform/wiki/%D0%98%D0%B7%D0%B2%D0%B5%D1%89%D0%B5%D0%BD%D0%B8%D0%B5)
* [**Комментарий**](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BE%D0%BC%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%80%D0%B8%D0%B9)
* [**Уведомления**](https://github.com/apostoldevel/db-platform/wiki/%D0%A3%D0%B2%D0%B5%D0%B4%D0%BE%D0%BC%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F)
* [**Коды подтверждения**](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BE%D0%B4%D1%8B-%D0%BF%D0%BE%D0%B4%D1%82%D0%B2%D0%B5%D1%80%D0%B6%D0%B4%D0%B5%D0%BD%D0%B8%D1%8F)
* [**Реестр**](https://github.com/apostoldevel/db-platform/wiki/%D0%A0%D0%B5%D0%B5%D1%81%D1%82%D1%80)
* [**Ресурс**](https://github.com/apostoldevel/db-platform/wiki/%D0%A0%D0%B5%D1%81%D1%83%D1%80%D1%81)
* [**КЛАДР**](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%9B%D0%90%D0%94%D0%A0)
* **Конечные точки**
  * [**Документооборота**](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BE%D0%BD%D0%B5%D1%87%D0%BD%D1%8B%D0%B5-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%B4%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%BE%D0%BE%D0%B1%D0%BE%D1%80%D0%BE%D1%82%D0%B0)
  * [**Объекта**](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BE%D0%BD%D0%B5%D1%87%D0%BD%D1%8B%D0%B5-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%B0)
    * [**Адрес**](https://github.com/apostoldevel/db-platform/wiki/%D0%90%D0%B4%D1%80%D0%B5%D1%81-%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%B0)
    * [**Геолокация**](https://github.com/apostoldevel/db-platform/wiki/%D0%93%D0%B5%D0%BE%D0%BB%D0%BE%D0%BA%D0%B0%D1%86%D0%B8%D1%8F-%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%B0)
    * [**Группы**](https://github.com/apostoldevel/db-platform/wiki/%D0%93%D1%80%D1%83%D0%BF%D0%BF%D1%8B-%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%B0)
    * [**Данные**](https://github.com/apostoldevel/db-platform/wiki/%D0%94%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5-%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%B0)
    * [**Файл**](https://github.com/apostoldevel/db-platform/wiki/%D0%A4%D0%B0%D0%B9%D0%BB%D1%8B-%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%B0)
  * [**Классов**](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BE%D0%BD%D0%B5%D1%87%D0%BD%D1%8B%D0%B5-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D0%BE%D0%B2)
    - [Адрес (address)](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BB%D0%B0%D1%81%D1%81:-%D0%90%D0%B4%D1%80%D0%B5%D1%81-(address))
    - [Задание (job)](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BB%D0%B0%D1%81%D1%81:-%D0%97%D0%B0%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-(job))
    - [Клиент (client)](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BB%D0%B0%D1%81%D1%81:-%D0%9A%D0%BB%D0%B8%D0%B5%D0%BD%D1%82-(client))
    - [Сообщение (message)](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BB%D0%B0%D1%81%D1%81:-%D0%A1%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D0%BD%D0%B8%D0%B5-(message))
    - [Устройство (device)](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BB%D0%B0%D1%81%D1%81:-%D0%A3%D1%81%D1%82%D1%80%D0%BE%D0%B9%D1%81%D1%82%D0%B2%D0%BE-(device))
  - [Аутентификация (authenticate)](https://github.com/apostoldevel/db-platform/wiki/%D0%90%D1%83%D1%82%D0%B5%D0%BD%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D1%8F)
  - [Авторизация (authorize)](https://github.com/apostoldevel/db-platform/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)
  - [Кто я? (whoami)](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D1%82%D0%BE-%D1%8F%3F)

# Реализованные проекты

Реализованные на **Апостол CRM** проекты:

* [Ship Safety ERP](https://ship-safety.ru) - Автоматизированная ERP-система управления безопасностью для судоходных компаний;
* [CopyFrog](https://copyfrog.ai) - Платформа на базе искусственного интеллекта для создания уникальных изображений, рекламных текстов, видеокреативов и маркетинговых описаний для продуктов и услуг;
* [Talking to AI](https://t.me/TalkingToAIBot) - Чат-бот в Telegram для общения с искусственным интеллектом;
* [OCPP CSS](http://ocpp-css.ru) - Облачная SaaS-платформа для управления зарядными станциями для электромобилей;
* [PlugMe](https://plugme.ru) - Система управления зарядными станциями/Charging Station Management System (CSMS);
* [DEBT-Master](https://debt-master.ru) - Система для автоматизации работ с дебиторской задолженностью потребителей – должников за коммунальные услуги;
* [BitDeals](https://testnet.bitdeals.org/info/about) - Система арбитража для совершения сделок с использованием криптовалюты BTC.