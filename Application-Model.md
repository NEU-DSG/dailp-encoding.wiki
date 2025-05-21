This section details the technical structure of the DAILP application, focusing on the integration and function of its core technologies: WordPress (WP), the frontend, GraphQL (GQL), and the database. It serves as an entry point for developers to understand the system architecture and data flow.

[Diagram of application stack?]

# WordPress (WP) Technical Details

## Front-end

The frontend is a single-page application (SPA) built using modern, accessible, and performant tools. It emphasizes usability for researchers, community members, and developers.

- Frameworks: React + Typescript
- Reakit for accessibility

## GraphQL
- Role of GQL as the main query language
- Connection between frontend and backend
- How schemas map to DB and WP content
- Prepared queries for data exchange 
- Graphql is the only thing interacting with the database, increases security  
- Mutations w off guard, users signed in with level of access 

## Database Design
- Core tables, documents, google sheets
- Parts of application + how they communicate with each other 

- Data migration
- Infrastructure
