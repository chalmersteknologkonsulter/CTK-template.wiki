## System design

System design of each project is necessary to be added in the wiki of the corresponding project. It helps both developers and companies to understand the system design decision made by the developers. Both a higher level system design as well as a lower level system design is necessary. 

You can use [Diagrams.net](https://app.diagrams.net/) (previously known as [Draw.io](https://draw.io)) to create the designs of your system.

This is necessary as it will become handy during project handover as well as for future critical system design decisions.

## API documentation

REST software architectural design is usually being used for the development of APIs. If the project requires api endpoints in the backend, it is necessary to create a documentation so that the frontend developers will be able to integrate it for the frontend. It is necessary to follow a generic guideline while developing the api.

All the api in production should be deployed to `api.<organization>.<domain>/<version_number>`. 
For example, `api.ctk.se/v1` is a sample api standard for creating endpoints for CTK's website.

It is necessary to document the API endpoints using api management tools. Some of them are provided below.

1. [Swagger UI](https://swagger.io/tools/swagger-ui/)\* - All projects that is using an API should have Swagger added to their API endpoint. A link to the deployed API having Swagger should be added to the wiki under `API endpoint` inside `System documentation`.

2. [Postman](https://postman.com/) - Developers can maintain postman for their team, however remember that postman has limitation when it comes to free-tier.

3. [Insomnia](https://insomnia.rest/) - Good alternative for Postman. Have support for GraphQL as well.

\* - _Important to have this in your project wiki_