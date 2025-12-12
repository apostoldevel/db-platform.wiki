# PostgreSQL Framework for Backend Development

**PostgreSQL Framework for backend development** — это платформа для создания современных и надёжных серверных решений на базе **PostgreSQL**.

_Система_ превращает СУБД PostgreSQL в полноценный backend: от ядра данных и бизнес-логики до REST API и интеграции с внешними сервисами.

---

## Что даёт платформа

- **Готовый backend как конечный продукт**  
  Конечным результатом разработки на платформе является полностью готовая к эксплуатации серверная часть автоматизированной информационной системы.

- **Быстрый старт для веб и мобильных приложений**  
  Платформа идеально подходит для:
  - веб-приложений (Single Page Application, [SPA](https://ru.wikipedia.org/wiki/%D0%9E%D0%B4%D0%BD%D0%BE%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%87%D0%BD%D0%BE%D0%B5_%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5)),
  - мобильных приложений,
  - интеграции с внешними системами и сервисами.

- **Прозрачный и документированный REST API**  
  REST API серверной части описан с помощью [спецификации OpenAPI](https://github.com/OAI/OpenAPI-Specification) и доступен через [Swagger UI](https://github.com/swagger-api/swagger-ui).  
  Это упрощает интеграцию, генерацию клиентских SDK и ускоряет работу фронтенд-команд.

  Пример публичной документации:
  - [OCPP CSS API](https://ocpp-css.com/docs/)

- **Опциональный модуль администрирования**  
  По желанию серверная часть может быть дополнена модулем администрирования в виде веб-приложения, что позволяет оперативно управлять конфигурацией, данными и пользователями.

---

## С чего начать

### Введение

* [**Система**](https://github.com/apostoldevel/db-platform/wiki/%D0%A1%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0) — общая концепция и принципы работы  
* [**Серверное приложение**](https://github.com/apostoldevel/db-platform/wiki/%D0%A1%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%BD%D0%BE%D0%B5-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5) — транспортный уровень и точки входа  
* [**Архитектура**](https://github.com/apostoldevel/db-platform/wiki/%D0%90%D1%80%D1%85%D0%B8%D1%82%D0%B5%D0%BA%D1%82%D1%83%D1%80%D0%B0) — как устроено взаимодействие компонентов  
* [**Документооборот**](https://github.com/apostoldevel/db-platform/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%BE%D0%BE%D0%B1%D0%BE%D1%80%D0%BE%D1%82) — работа с документами и процессами  
* [**Отчёты**](https://github.com/apostoldevel/db-platform/wiki/%D0%9E%D1%82%D1%87%D1%91%D1%82%D1%8B) — построение отчётности и аналитики  

### Общее

* [**Знакомство с API**](https://github.com/apostoldevel/db-platform/wiki/%D0%97%D0%BD%D0%B0%D0%BA%D0%BE%D0%BC%D1%81%D1%82%D0%B2%D0%BE-%D1%81-API) — базовые принципы работы  
* [**Доступ к API**](https://github.com/apostoldevel/db-platform/wiki/%D0%94%D0%BE%D1%81%D1%82%D1%83%D0%BF-%D0%BA-API) — токены, авторизация, права  
* [**Динамический метод**](https://github.com/apostoldevel/db-platform/wiki/%D0%94%D0%B8%D0%BD%D0%B0%D0%BC%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D0%B9-%D0%BC%D0%B5%D1%82%D0%BE%D0%B4) — универсальный вызов методов  
* [**Параметры запроса для списка**](https://github.com/apostoldevel/db-platform/wiki/%D0%9F%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B-%D0%B7%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D0%B0-%D0%B4%D0%BB%D1%8F-%D1%81%D0%BF%D0%B8%D1%81%D0%BA%D0%B0) — фильтрация, сортировка, пагинация  

---

## API

_Система_ предоставляет богатый набор готовых API для типовых задач корпоративных приложений:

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

**Конечные точки:**

* [**Документооборота**](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BE%D0%BD%D0%B5%D1%87%D0%BD%D1%8B%D0%B5-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%B4%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%BE%D0%BE%D0%B1%D0%BE%D1%80%D0%BE%D1%82%D0%B0)  
* [**Объекта**](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BE%D0%BD%D0%B5%D1%87%D0%BD%D1%8B%D0%B5-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%B0)  
  * [**Адрес**](https://github.com/apostoldevel/db-platform/wiki/%D0%90%D0%B4%D1%80%D0%B5%D1%81-%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%B0)  
  * [**Геолокация**](https://github.com/apostoldevel/db-platform/wiki/%D0%93%D0%B5%D0%BE%D0%BB%D0%BE%D0%BA%D0%B0%D1%86%D0%B8%D1%8F-%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%B0)  
  * [**Группы**](https://github.com/apostoldevel/db-platform/wiki/%D0%93%D1%80%D1%83%D0%BF%D0%BF%D1%8B-%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%B0)  
  * [**Данные**](https://github.com/apostoldevel/db-platform/wiki/%D0%94%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5-%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%B0)  
  * [**Файл**](https://github.com/apostoldevel/db-platform/wiki/%D0%A4%D0%B0%D0%B9%D0%BB%D1%8B-%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%B0)  
* [**Классов**](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BE%D0%BD%D0%B5%D1%87%D0%BD%D1%8B%D0%B5-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D0%BE%D0%B2)  
  * [Адрес (address)](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BB%D0%B0%D1%81%D1%81:-%D0%90%D0%B4%D1%80%D0%B5%D1%81-(address))  
  * [Задanie (job)](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BB%D0%B0%D1%81%D1%81:-%D0%97%D0%B0%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-(job))  
  * [Клиент (client)](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BB%D0%B0%D1%81%D1%81:-%D0%9A%D0%BB%D0%B8%D0%B5%D0%BD%D1%82-(client))  
  * [Сообщение (message)](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BB%D0%B0%D1%81%D1%81:-%D0%A1%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D0%BD%D0%B8%D0%B5-(message))  
  * [Устройство (device)](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BB%D0%B0%D1%81%D1%81:-%D0%A3%D1%81%D1%82%D1%80%D0%BE%D0%B9%D1%81%D1%82%D0%B2%D0%BE-(device))  
* [Аутентификация (authenticate)](https://github.com/apostoldevel/db-platform/wiki/%D0%90%D1%83%D1%82%D0%B5%D0%BD%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D1%8F)  
* [Авторизация (authorize)](https://github.com/apostoldevel/db-platform/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)  
* [Кто я? (whoami)](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D1%82%D0%BE-%D1%8F%3F)  

---

## Реализованные проекты

Решения на базе **Апостол CRM** и _Системы_ уже используются в реальных продуктах:

* [Ship Safety ERP](https://ship-safety.ru) — автоматизированная ERP-система управления безопасностью для судоходных компаний;  
* [CopyFrog](https://copyfrog.ai) — платформа на базе ИИ для создания уникальных изображений, рекламных текстов, видеокреативов и маркетинговых описаний;  
* [Talking to AI](https://t.me/TalkingToAIBot) — чат-бот в Telegram для общения с искусственным интеллектом;  
* [OCPP CSS](http://ocpp-css.ru) — облачная SaaS-платформа для управления зарядными станциями для электромобилей;  
* [PlugMe](https://plugme.ru) — система управления зарядными станциями / Charging Station Management System (CSMS);  
* [DEBT-Master](https://debt-master.ru) — система автоматизации работы с дебиторской задолженностью потребителей за коммунальные услуги;  
* [BitDeals](https://testnet.bitdeals.org/info/about) — система арбитража для сделок с использованием криптовалюты BTC.  

Эти проекты демонстрируют, что платформа подходит как для отраслевых B2B‑решений, так и для массовых онлайн‑сервисов и продуктов на базе искусственного интеллекта.