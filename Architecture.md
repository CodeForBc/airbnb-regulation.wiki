## Overall Project Architecture (as of Jun 2025)

`airbnb-regulation` repository contains two microservices:
 * Harvester
 * Policy Processor

Both microservices run on a django server inside a docker container. Both services update a common Postgres database. This database powers the frontend UI dashboards running Graphana.

The entire system runs on an AWS EC2 with PostGresDB running on Amazon RDS.

### Component Information

#### Harvester
Harvester gets invoked by `harvest-listings/` GET endpoint on the django server. This service runs a Celery task and scrapes the listing data from the web based on the latitude and longitude information and publishes the data to the PostGres DB. Latitudes and Longitude define the scope of geographic area to find the listings. This information can be found inside `CITY_COORDINATE_BOUNDARY`. Based on these co-ordinates, the harvester creates dynamic rectagular boxes and spawns `ListingSpiders` (using Scrapy). These spiders hit the AirBnB servers to find listings. These listings are then processed to extract detailed information and stored inside `Listing` table in the PostGres DB.

#### Policy Processor
Policy Processor gets invoked by `evaluate-policies` GET endpoint on the django server. It runs on a separate docker container than Harvester.  The GET endpoint expects a `rundate` parameter that policy processor uses to fetch the data stored by Harvester in the PostGres DB. These listings are evaluated against a set of policies (currently: `IssuedRegistrationNumberPolicy` & `ValidRegistrationNumberPolicy`) and the output is stored inside `ListingPolicyResult` table in the PostGres DB.

## Architecture Diagram
![CodeForBCPolicyScoutArchitectureV4 drawio](https://github.com/user-attachments/assets/24854984-2e99-40ea-aff2-b891ababa37e)




**Data Flow**:
1. A cron job invokes Harvester by hitting `harvest-listings/` GET endpoint on the Django server running on docker.
2. Harvester creates a celery task.
3. Celery task spawns Scrapy Spiders which hit AirBNB servers to extract listing information.
4. Celery task puts the extracted information to the PostGres DB.
5. Another cron job invokes Policy Processor by hitting `evaluate-policies` GET endpoint on the Django server running on docker.
6. Policy Processor fetches the listings from the PostGresDB based on the current date.
7. Policy Processor identifies whether or not the listing is valid by running a series of policies. Evaluation of certain policies (.e.g. identifying if the listing has a valid business license) require hitting public internet (e.g. `opendata.vancouver.ca` in case of business license validation).
8. Policy Processor puts processed results into the PostGresDB.
9. Graphana server hits the PostGresDB to power the dashboard.

**Known Architectural Issues**:
* Harvester and Policy Processer run as cron expressions and rely on the date to create/fetch listings. Policy processor can only begin processing records after Harvester finishes running. This timing is currently based on estimates on how much records we process based on our geographical size and location that coordinates point. If policy processor gets invoked before harvester is finished - certain listings will skipped getting evaluated.
  * The architecture can be made event-driven for a more robust integration.
* If any Celery Task gets throttled multiple times from the airbnb server and the harvester fails - the listing is missed. 
  * There needs to be a Dead Letter Queue (DLQ) to put the listing that did not get harvested with the details.
* When the harvester is invoked, there is no graceful way to stop the harvester other than killing the celery task container.
  * We need to expose another endpoint to stop the harvester
* Policy Processor blocks the django endpoint while it runs. It can get invoked twice which might create race conditions between the two runs.
  * Policy Processor runs need to be event driven with a deterministic batch size for each run.
* HTTP GET is a idempotent operation but neither `harvest-listings/` nor `evaluate-policies` are truly idempotent as they consume API key quota from the dependent services. They both update the database however, they runs should not create duplicate records if the rundate is same for both the operations.


## Database Schema
[Database File](https://lucid.app/lucidchart/6356646a-e0b3-4012-8b31-838c5b580b2c/edit?invitationId=inv_c737c387-fee0-4019-b633-f17e4f8888e3&page=0_0#)
    
![image](https://github.com/user-attachments/assets/b4c27fd0-b20c-44a0-8848-505109412ce0)


