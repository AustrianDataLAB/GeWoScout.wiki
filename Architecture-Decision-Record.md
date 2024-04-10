15.03.2024 We're going full serverless on Azure
* Entails the following
  * Scrapers as Functions
  * CosmosDB as primary DB
  * Notification generation as Function
  * Backend API as Functions
* Reason: We have no constant workload. The scrapers are triggered only periodically. The backend can easily scale according to the number of requests coming in.

18.03.2024 Use Azure Active Directory for authentication
* Reason: We don't have to handle/store user secrets and authorize them directly
* Assumption: AD will provide us with a JWT or something similar so we can do stateless authorization at the backend API

25.03.2024 We don't need Azure API Management
* Reason: Constanze said we probably won't need and don't know better ourselves.

02.04.2024 Use an Azure queue to decouple scrapers and DB integration
* Reason: We can remove the DB insert logic from the scrapers and build an individual component (i.e. the DB integrator function) which handles inserting data into the DB. This allows the DB and the scraper devs to move faster independently of one another, because it is easier to fix the queue message scheme than the DB scheme.
* Entails: We need to develop a separate function which actually handles the DB inserts.

02.04.2024 We need an additional periodic function for detecting GeWos that aren't available anymore
* Reason: Currently, the GeWo listings are constantly updated by the scrapers after each run. If a GeWo isn't available anymore, it won't be removed automatically. This should be done by a periodic job (implemented as an Azure function) that removes all listings where the lastUpdated field is too far in the past.

03.04.2024 GeWo listings data modelling (DB scheme): use city as partition key
* Reason: Data needs to be partitioned in a way that makes our queries as efficient as possible
* Entails: Point reads need city + id and list queries need a fixed city

05.04.2024 Paginated GeWo listing queries will use continuation tokens
* Reason: To make paginated CosmosDB efficient, we need to use continuation tokens. The result of a query will be a list of results and a continuation token if there are more entries available. CTs allow only fetching one page after the other, without "jumping around" or fetching the last page. Only fetching the next page is supported. This behavior should be sufficient, as already queried entries can be cached by the user (i.e. the frontend).

09.04.2024 The code for the Azure Functions App will be deployed using Terraform using the zip_file directive to package the contents into a file.
* Reason: This way, the individual functions directly correspond to the current state inside git.

09.04.2024 If possible, all Azure Functions should be implemented using Golang custom handlers.
* Reason: Golang can be compiled and uploaded as a bin and is very efficient. At the moment, the dev team has only http triggers working, but not CosmosDB and Queue triggers. If this is not possible, the non-http triggered functions will be implemented in either Python or C# and deployed as a separate Function App.


