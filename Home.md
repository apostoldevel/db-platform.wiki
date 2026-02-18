# PostgreSQL Framework for Backend Development

**PostgreSQL Framework for backend development** is a platform for building modern, reliable server solutions based on **PostgreSQL**.

The _System_ turns PostgreSQL into a full-fledged backend: from the data core and business logic to REST API and external service integration.

---

## What the Platform Provides

- **Production-ready backend**
  The end result of developing on the platform is a fully operational server-side automated information system.

- **Quick start for web and mobile applications**
  The platform is ideal for:
  - Web applications (Single Page Application, [SPA](https://en.wikipedia.org/wiki/Single-page_application))
  - Mobile applications
  - Integration with external systems and services

- **Transparent and documented REST API**
  The server-side REST API is described using the [OpenAPI specification](https://github.com/OAI/OpenAPI-Specification) and accessible via [Swagger UI](https://github.com/swagger-api/swagger-ui), simplifying integration, client SDK generation, and frontend team workflows.

- **Optional administration module**
  The server part can be supplemented with a web-based administration module for managing configuration, data, and users.

---

## Getting Started

### Concepts

* [**System**](01-System) — General concepts and operating principles
* [**Server Application**](03-Server-Application) — Transport layer and entry points
* [**Architecture**](02-Architecture) — How components interact
* [**Workflow**](04-Workflow) — Working with documents and processes
* [**Reports**](05-Reports) — Building reports and analytics

### API Guide

* [**API Introduction**](10-API-Introduction) — Basic principles
* [**API Access**](11-API-Access) — Tokens, authorization, permissions
* [**Dynamic Methods**](12-Dynamic-Methods) — Universal method invocation
* [**Query Parameters**](13-Query-Parameters) — Filtering, sorting, pagination

---

## API Reference

The _System_ provides a rich set of ready-made APIs for typical enterprise application tasks:

### Authentication & Session

* [**Connection**](20-Connection) — Connectivity test (ping, time)
* [**Registration**](21-Registration) — User sign-up
* [**Authorization (OAuth 2.0)**](22-Authorization-OAuth2) — Token management
* [**Sign In**](23-Sign-In) — User login
* [**Sign Out**](24-Sign-Out) — User logout
* [**Password Recovery**](25-Password-Recovery) — Multi-step password reset
* [**Verification Codes**](26-Verification-Codes) — Email/phone verification
* [**Authentication**](27-Authentication) — Session authentication
* [**Authorization**](28-Authorization) — Session authorization check
* [**Who Am I?**](29-Who-Am-I) — Current user profile

### Core Services

* [**Current Parameters**](30-Current-Parameters) — Query session settings
* [**Session**](31-Session) — Session parameter management
* [**Locale**](32-Locale) — Language selection
* [**Resource**](33-Resource) — Multilingual resource tree
* [**Registry**](34-Registry) — Hierarchical key-value storage
* [**Event Log**](35-Event-Log) — System event logging
* [**Notice**](36-Notice) — User notifications
* [**Comment**](37-Comment) — Hierarchical comments
* [**Notification**](38-Notification) — Real-time change notifications
* [**KLADR**](39-KLADR) — Russian address classifier

### Object & Workflow Endpoints

* [**Workflow Endpoints**](40-Workflow-Endpoints) — Entity, class, action, state, method
* [**Object Endpoints**](41-Object-Endpoints) — Generic object CRUD
  * [Object Groups](42-Object-Groups) — Grouping objects
  * [Object Links](43-Object-Links) — Object relationships
  * [Object Files](44-Object-Files) — File attachments
  * [Object Data](45-Object-Data) — Arbitrary data storage
  * [Object Address](46-Object-Address) — Postal addresses
  * [Object Geolocation](47-Object-Geolocation) — GPS coordinates
* [**Class Endpoints**](48-Class-Endpoints) — Per-class REST patterns

---

## Internals & Developer Guide

### Schema & Internals

* [**Schema Overview**](60-Schema-Overview) — Database schemas, users, two-layer architecture
* [**Database Tables**](61-Database-Tables) — Complete table reference by module
* [**Function Reference**](62-Function-Reference) — Naming conventions and patterns
* [**Entity System Internals**](63-Entity-System-Internals) — Object hierarchy and lifecycle
* [**Access Control**](64-Access-Control) — Three-layer permission system (ACU/AMU/AOU)
* [**Observer (Pub/Sub)**](65-Observer-PubSub) — Publisher/listener event system

### Configuration Developer Guide

* [**Configuration Guide**](70-Configuration-Guide) — Creating a new Configuration
* [**Creating an Entity**](71-Creating-Entity) — Step-by-step entity tutorial
* [**Creating a Document**](72-Creating-Document) — Document class tutorial
* [**Creating a Reference**](73-Creating-Reference) — Reference class tutorial
* [**Workflow Customization**](74-Workflow-Customization) — Custom states, methods, transitions
* [**REST Endpoint Guide**](75-REST-Endpoint-Guide) — Writing REST dispatchers
* [**Event Handler Guide**](76-Event-Handler-Guide) — Writing event handlers

### Operations

* [**Installation**](80-Installation) — Database setup and management

---

## Projects Built on the Platform

Solutions based on the Platform are already in production:

* [Ship Safety ERP](https://ship-safety.ru) — Automated ERP system for maritime safety management
* [CopyFrog](https://copyfrog.ai) — AI-powered platform for generating images, ad copy, and marketing content
* [Talking to AI](https://t.me/TalkingToAIBot) — Telegram chatbot for AI conversations
* [OCPP CSS](http://ocpp-css.ru) — Cloud SaaS platform for EV charging station management
* [PlugMe](https://plugme.ru) — Charging Station Management System (CSMS)
* [DEBT-Master](https://debt-master.ru) — Utility debt collection automation system
* [BitDeals](https://testnet.bitdeals.org/info/about) — BTC cryptocurrency arbitration system

These projects demonstrate that the platform is suitable for both industry-specific B2B solutions and mass-market online services and AI-based products.
