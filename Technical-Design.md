This document provides an overview of the technical architecture of the Digital Archive of Indigenous Language Persistence (DAILP) project, detailing the components and technologies utilized across the application stack.​

# Application Model (Parts of the stack)

The DAILP application is structured into several key components, each responsible for specific functionalities:

## Front-end

The front-end is written in [TypeScript](https://www.typescriptlang.org/), built with [React](https://reactjs.org/) and [vite-plugin-ssr](https://vite-plugin-ssr.com/).

- [Accessibility guidelines](https://github.com/NEU-DSG/dailp-encoding/wiki/Front-end-&-Web-Accessibility-Implementation)
- Use [reakit](https://reakit.io/docs/get-started/) components when possible

## Back-end

All back-end code is written in [Rust](https://rust-lang.org) because it focuses on type safety and compile-time program validation, allowing us to write robust code easily.

- [Infrastructure](https://github.com/NEU-DSG/dailp-encoding/wiki/Back-end-Infrastructure)
- [Data Representation](https://github.com/NEU-DSG/dailp-encoding/wiki/Data-Representation)
- [Data Migration](https://github.com/NEU-DSG/dailp-encoding/wiki/Data-Migration)



## Development Resources
Here are a few resources that may be helpful during development or if you just want to explore the technical details of the project.

- [Development Processes](https://github.com/NEU-DSG/dailp-encoding/wiki/Development-Processes): How we manage development and contributions
- [GraphQL Playground](https://dailp.northeastern.edu/api/graphql): Inspect the GraphQL schema that governs DAILP data, and make real queries against our lexical resources and Cherokee corpus.
- [Back-end Documentation](https://dailp.northeastern.edu/rustdoc/dailp): Check out the documentation for all of the back-end code, which is written in Rust. This documentation is generated with [`rustdoc`](https://doc.rust-lang.org/rustdoc/what-is-rustdoc.html).
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/checklist.html): Follow these guidelines where possible when working on library code, like the `dailp` crate (in the `types` folder).