![Architecture Diagram](https:
![CodeForBCPolicyScoutArchitectureV3 drawio](https://github.com/user-attachments/assets/a4eeb445-f399-488a-ae31-17eae7113e31)

### Overall Project Architecture (as of Jun 2025)
`airbnb-regulation` repository contains two microservices
 * Harvester
 * Policy Processor

Both microservices run on a django server inside a docker container. Both services update a common Postgres database. This database powers the frontend UI dashboards running Graphana.

The entire system runs on an AWS EC2 with PostGresDB running on Amazon RDS.

## Harvester
This service scrapes the listing data from the web based on the latitude and longitude information and publishes the data to the PostGres DB.
Latitudes and Longitude define the scope of geographic area to find the listings. This information is put inside `CITY_COORDINATE_BOUNDARY`. Based on these co-ordinates, the harvester creates dynamic rectagular boxes and hits the AirBnB servers to find listings. These listings are then passed to 

* 
* Data Injection Module
    * Ingest data from Airbnb
    * Map and validate data
    * Store in database
* Listing Processing
    * Go through each listing from database
    * Integrate with external government sources
    * Determine policy breach

airbnb-regulation-repo
* Repository for the project
* Candidate Tables
    * airbnb listings
    * airbnb regulations
    * settings
    * policy settings

airbnb-regulation-dashboard
* dashboard and UI for the application
* use Grafana
* Basic stats
    * number of listings
        * apartments
        * rooms
        * whole house
        * etc...
    * number of illegal listings
    * average days available
    * average days available (illegal airbnbs)
    * etc...


## Database Schema
[Database File](https://lucid.app/lucidchart/6356646a-e0b3-4012-8b31-838c5b580b2c/edit?invitationId=inv_c737c387-fee0-4019-b633-f17e4f8888e3&page=0_0#)
    
![image](https://github.com/user-attachments/assets/b4c27fd0-b20c-44a0-8848-505109412ce0)


