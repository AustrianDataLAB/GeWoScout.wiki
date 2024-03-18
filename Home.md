# Project GeWoScout

## Description

TODO

## Team
* Bartosz Błachut - PO, DevOps
* Julia Smejkal - Frontend
* Laurenz Kirchmayr - Backend (Scrapers), DevOps
* Michael Köppl - Backend (DB, Notifications)
* Nikolaus Spring - PO, Backend (DB, Notifications)
* Michael Kurz - Backend, Frontend
* Guilherme Oliveira - Backend (Scrapers), DevOps

## TODOs for first meeting with Constanze
1. UX sketch (Julia, Gui, Bartosz)
2. High-level architecture sketch (everyone)
3. Timeline, Milestones (Julia, Nikolaus, Gui)
4. Budget estimate (Michael Köppl, Nikolaus)
5. UI Wireframes (Julia, Michael Kurz, Laurenz)
6. List GeWo websites to be used (Bartosz)
7. What data to store (Bartosz, Laurenz)
8. Service interfaces (tbd)
9. Interaction graphs (tbd)
10. Data models e.g. ER (Laurenz, Michael Köppl)

## Architecture
### Components
#### Scrapers

* Scrape information from Genossenschafts websites.
* Implemented as series of Azure Functions.
* One function dedicated to each of the 10 predefined providers.
* Triggered periodically, e.g. every 5 minutes, by Azure Function Timer Triggers.

#### CosmosDB

* Primary DB for storing scraped GeWo data and user (notification) preferences.
* Usage of change feed to trigger notifications when new GeWos are added.

#### Notification Generation Function

* An Azure Function that is triggered by CosmosDB's change feed.
* Checks user preferences and queries users that are interested in the new GeWo.
* Generate notifications for matching new listings. (could be put in another function)

#### Azure Communication Service

* Sends email notifications to users about new GeWos that match their preferences.
* Triggered by the Notification Generation Function.
* Alternative/Extension: Use Azure Notification Service for mobile notifications.

#### Frontend (Azure Static Web App)

* Host of the JS Web App that users interact with.
* Allows users to
  * Browse flats
  * Manage notification settings

#### Azure Static Web App Backend

* Set of Azure Functions that form the backend for the frontend application.
* Handling of business logic, e.g. querying/filtering/sorting of flat data, processing user preferences, etc.

