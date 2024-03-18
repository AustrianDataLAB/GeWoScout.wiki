# Architecture

## Overview Diagram

![GeWoScoutArch](https://github.com/AustrianDataLAB/GeWoScout/assets/54682104/dd69e00d-9355-4765-835e-54b7167d0d54)

## Components
### Scrapers

* Scrape information from Genossenschafts websites.
* Implemented as series of Azure Functions.
* One function dedicated to each of the 10 predefined providers.
* Triggered periodically, e.g. every 5 minutes, by Azure Function Timer Triggers.

### CosmosDB

* Primary DB for storing scraped GeWo data and user (notification) preferences.
* Usage of change feed to trigger notifications when new GeWos are added.

### Notification Generation Function

* An Azure Function that is triggered by CosmosDB's change feed.
* Checks user preferences and queries users that are interested in the new GeWo.
* Generate notifications for matching new listings. (could be put in another function)

### Azure Communication Service

* Sends email notifications to users about new GeWos that match their preferences.
* Triggered by the Notification Generation Function.
* Alternative/Extension: Use Azure Notification Service for mobile notifications.

### Frontend (Azure Static Web App)

* Host of the JS Web App that users interact with.
* Allows users to
  * Browse flats
  * Manage notification settings

### Azure Static Web App Backend

* Set of Azure Functions that form the backend for the frontend application.
* Handling of business logic, e.g. querying/filtering/sorting of flat data, processing user preferences, etc.