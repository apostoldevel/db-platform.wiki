<!-- Wiki page: Section 03 | Source: Серверное-приложение.md -->

# Server Application

To interact with the [System](01-System) API, a specialized **Server Application** is used, built on the [Apostol](https://github.com/apostoldevel/apostol) framework and designed around the System's architecture.

---

Each project is assembled as a unique server solution from a set of ready-made modules:

## Auth Server

The **Auth Server** is developed based on the **OAuth 2.0** specification [RFC 6749](https://tools.ietf.org/html/rfc6749) and the **OpenID Connect** extension.

The Auth Server simplifies user access to applications by allowing the use of existing social network accounts or, for example, a Google account or an ESIA (Russian Government Services) account.

[Detailed documentation is available at this link.](https://github.com/apostoldevel/module-AuthServer)

## App Server

The **App Server** is used for remote procedure invocation using the [REST](https://en.wikipedia.org/wiki/REST) (Representational State Transfer) architectural style.

[Detailed documentation is available at this link.](https://github.com/apostoldevel/module-AppServer)

## WebSocket API

The **WebSocket API** provides the ability to connect to the System API and transmit requests over the [WebSocket](https://en.wikipedia.org/wiki/WebSocket) protocol.

[Detailed documentation is available at this link.](https://github.com/apostoldevel/module-WebSocketAPI)

## Message Server

The **Message Server** is used for sending messages and interacting with external systems. It handles outgoing message delivery via SMTP (email), Firebase Cloud Messaging (push notifications), and external APIs.

[Detailed documentation is available at this link.](https://github.com/apostoldevel/process-MessageServer)

## Report Server

The **Report Server** is used for running reports in asynchronous mode. It monitors report_ready documents and executes the associated PL/pgSQL routines to generate output files.

[Detailed documentation is available at this link.](https://github.com/apostoldevel/process-ReportServer)

## Task Scheduler

The **Task Scheduler** is used for one-time or periodic execution of tasks at a specified time. It monitors job objects and triggers their execution based on the configured schedule and program.

[Detailed documentation is available at this link.](https://github.com/apostoldevel/process-TaskScheduler)

## File Server

The **File Server** is used for retrieving object files via a direct URL link, whether stored in the database, on the server filesystem, or on external data sources (S3 storage).

[Detailed documentation is available at this link.](https://github.com/apostoldevel/module-FileServer)

## Postgres Fetch

**PGFetch** provides the ability to send and receive HTTP requests from within PL/pgSQL code. This enables PostgreSQL functions to make outbound HTTP calls to external services, APIs, and webhooks.

[Detailed documentation is available at this link.](https://github.com/apostoldevel/module-PGFetch)

[Article on GitHub](https://github.com/apostoldevel/apostol/blob/master/doc/ARTICLE.md)

[Article on Habr (Russian)](https://habr.com/ru/articles/767442/)

## Postgres File

**PGFile** provides the ability to interact with files through a PostgreSQL table. It bridges the gap between the database and the filesystem, allowing PL/pgSQL code to read and write files.

[Detailed documentation is available at this link.](https://github.com/apostoldevel/module-PGFile)

## Postgres HTTP

**PGHTTP** provides the ability to receive and process inbound HTTP requests directly in PL/pgSQL code. Unlike the REST API dispatcher, PGHTTP handles raw HTTP requests for specialized endpoints.

[Detailed documentation is available at this link.](https://github.com/apostoldevel/module-PGHTTP)

## Stream Server

The **Stream Server (UDP Server)** is designed for receiving and transmitting data from mobile devices and Internet of Things (IoT) devices over the UDP protocol.

[Detailed documentation is available at this link.](https://github.com/apostoldevel/process-StreamServer)

---

When needed, the **Server Application** is extended with custom modules -- for example, a [Telegram Bot](https://github.com/apostoldevel/apostol-pgtg) -- and the project itself with microservices. Interaction with these microservices occurs directly from PostgreSQL thanks to [PGFetch](https://github.com/apostoldevel/module-PGFetch), enabling the implementation of complex high-load systems.

The **Server Application** is compiled from source code as a Linux system service, ensuring predictability, manageability, and easy integration into existing infrastructure.

A finished project based on the [System](01-System) can be deployed in containers and managed by modern orchestration systems -- Docker Compose or Kubernetes -- simplifying scaling, updating, and maintenance in any environment: from test stands to production clusters.
