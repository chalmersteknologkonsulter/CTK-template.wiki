## System design

System design of each project is necessary to be added in the wiki of the corresponding project. It helps both developers and companies to understand the system design decision made by the developers. Both a higher level system design as well as a lower level system design is necessary. 

You can use [Diagrams.net](https://app.diagrams.net/) (previously known as [Draw.io](https://draw.io)) to create the designs of your system.

This is necessary as it will become handy during project handover as well as for future critical system design decisions.

## Stack justification

After system design, it is necessary to confirm the development stack for the project. It can be of any variety, however, a proper justification is required to be presented both during the project kick-off meeting with the BAM as well as while having the initial project meeting with the client. This enables both the client and the developers to be on the same page through out the development process and tackle conflicts during discussion.

Some of the most common stack are:
1. MEAN (MongoDB, ExpressJS, Angular, NodeJS)
2. ASP.NET
3. MERN (MongoDB, ExpressJS, React, NodeJS)
4. React + Django
5. React + Spring Boot and more.

## API documentation

REST software architectural design is usually being used for the development of APIs. If the project requires api endpoints in the backend, it is necessary to create a documentation so that the frontend developers will be able to integrate it for the frontend. It is necessary to follow a generic guideline while developing the api.

All the api in production should be deployed to `api.<organization>.<domain>/<version_number>`. 
For example, `api.ctk.se/v1` is a sample api standard for creating endpoints for CTK's website.

External api (if you are using them), should also be documented in the API manager as well as in the wiki.

It is necessary to document the API endpoints using api management tools. Some of them are provided below.

1. [Swagger UI](https://swagger.io/tools/swagger-ui/)\* - All projects that is using an API should have Swagger added to their API endpoint. A link to the deployed API having Swagger should be added to the wiki under `API endpoint` inside `System documentation`.

2. [Postman](https://postman.com/) - Developers can maintain postman for their team, however remember that postman has limitation when it comes to free-tier.

3. [Insomnia](https://insomnia.rest/) - Good alternative for Postman. Have support for GraphQL as well.

## Other critical decision

Other critical decisions include choosing certain hosting type such as [SaaS](https://www.salesforce.com/in/saas/) or [Iaas](https://azure.microsoft.com/en-us/resources/cloud-computing-dictionary/what-is-iaas/), etc. This is just an example, but decisions can vary depending on the project. Any decisions made by the team regarding the development should be documented so that the developers as well as the management will have clear idea about the decisions.

\* - _Important to have this in your project wiki_

---

> EDITABLE SECTION (_you can remove the above section while editing the below section_)

## System design

> Add your system design documentations, diagram, etc. here for the project (_remove this line while editing_)

## Stack justification

> Fix a working development tech stack for your project and justify the reason for considering the stack (_remove this line while editing_)

## API documentation

> Add the links to Swagger (if the backend is deployed) and the Postman collection / Insomnia collection link for downloading it or accessing them. (_remove this line while editing_)

> Document the usage of external API (_remove this line while editing_) 

## Other critical decision

> This section is not mandatory, if there are no critical decisions apart from the system design as well as the stack justification, this can be avoided. (_remove this line while editing_) 