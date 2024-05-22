![Architecture Diagram](https://github.com/CodeForBc/airbnb-regulation/assets/40151580/3b09292e-b6b9-46aa-858a-ee44afcbec29)

airbnb-regulation
* Single Process that consist of two modules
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

![image](https://github.com/CodeForBc/airbnb-regulation/assets/19850401/7131d791-8c9c-4f3f-ae97-bd8731a879dc)
