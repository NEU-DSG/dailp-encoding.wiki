This document provides an overview of the technical architecture of the Digital Archive of Indigenous Language Persistence (DAILP) project, detailing the components and technologies utilized across the application stack.​

# Application Model (Parts of the stack)

The DAILP application is structured into several key components, each responsible for specific functionalities:

![flow chart for Technical Design page-3](https://github.com/user-attachments/assets/74a62086-928e-48f0-aab7-a14b9566f9b1)

## Front-end Technical Details

The front-end is written in [TypeScript](https://www.typescriptlang.org/), built with [React](https://reactjs.org/) and [vite-plugin-ssr](https://vite-plugin-ssr.com/).

- [Accessibility guidelines](https://github.com/NEU-DSG/dailp-encoding/wiki/Front-end-&-Web-Accessibility-Implementation)
  - Prioritize accessibility throughout UI components.
  - Use [reakit](https://reakit.io/docs/get-started/) components when possible for accessible, headless UI building blocks.

## Back-end

All back-end code is written in [Rust](https://rust-lang.org).

- [Infrastructure](https://github.com/NEU-DSG/dailp-encoding/wiki/Back-end-Infrastructure): Core setup, deployment configuration, and hosting environments.
- [Data Representation](https://github.com/NEU-DSG/dailp-encoding/wiki/Data-Representation): Schema design and data structures.
- [Data Migration](https://github.com/NEU-DSG/dailp-encoding/wiki/Data-Migration): Scripts and tools for updating or transferring datasets between versions.

## Development Resources
These resources support developers in contributing to or exploring DAILP’s codebase and infrastructure.

- [Development Processes](https://github.com/NEU-DSG/dailp-encoding/wiki/Development-Processes): Guidelines for contributing code and managing pull requests.
- [GraphQL Playground](https://dailp.northeastern.edu/api/graphql): Inspect the GraphQL schema that governs DAILP data, and make real queries against our lexical resources and Cherokee corpus.
- [Back-end Documentation](https://dailp.northeastern.edu/rustdoc/dailp): Check out the documentation for all of the back-end code, which is written in Rust. 
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/checklist.html): Follow these guidelines where possible when working on library code, like the dailp crate (in the types folder).