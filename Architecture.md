The solution contains 2x projects:
* The Web app
* A Test project
* GitHub Action workflow
* A Docker compose file

![Solution file explorer](https://malparty.fr/keywords/solution.png)

## The Web app (./KeywordsApp/)

### Overview
We follow Asp.net core MVC project standards.
Besides the Model/View/Controller folders, you will find:
* **Data**: Containing our Entity Framework Context and its configurations.
* **Migrations**: Containing the scripts to update the database
* **wwwroot**: Where the css/js/... libs are located
* **Areas**: Areas are only used by Authentication


### Authentication
Authentication is using default Microsoft.AspNetCore.Identity provider.
All logic/UI for Authentication is located in the Identity Area:

![Authentication is managed in the Identity Area](https://malparty.fr/keywords/authentication-area.png)


## A Test project
Running unit tests with X-Unit framework.

## GitHub Action workflow

* **Test**: Run unit tests on any Push.

## A Docker compose file

Currently only used to handle the Postgres DB. 