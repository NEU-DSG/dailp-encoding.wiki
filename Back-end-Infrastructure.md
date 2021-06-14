## Bird's Eye View

The back-end infrastructure for DAILP is built from a few different layers.

- Data storage: [MongoDB](https://www.mongodb.com/) three-node replica set deployed on [AWS EC2](https://aws.amazon.com/ec2/)
- Data access: [GraphQL](https://graphql.org/) server written in Rust deployed on [AWS Lambda](https://aws.amazon.com/lambda/)
- Data migration: Rust code that runs in [GitHub Actions](https://github.com/NEU-DSG/dailp-encoding/actions) on-demand
- Web hosting: [AWS Amplify](https://aws.amazon.com/amplify/) deployment

## Infrastructure Deployment

We currently deploy our back-end infrastructure with the [Serverless Framework](https://www.serverless.com/framework/docs/providers/aws/guide/functions/) and AWS Cloudformation templates. Infrastructure deployments run in GitHub Actions on every commit to the `main` git branch. At the moment, we only have one deployment environment that lives on the `library-dev` AWS account.

### Upcoming Changes

We are in the process of migrating to [Terraform](https://www.terraform.io/) for all infrastructure provisioning and back-end deployment because it more flexibly handles complex deployments across multiple environments. This becomes more relevant as we start deploying to the `library-prod` production AWS account from the `main` branch and move `library-dev` deployments to the `dev` branch.

This new deployment architecture will be driven by [Nix](https://nixos.org/manual/nix/stable/#chap-introduction), a purely functional package manager, because it makes builds perfectly reproducible across machines with pinned package versions and immutable build outputs. Nix makes building and running the exact same program in many places exceedingly easy. We will also use [terranix](https://terranix.org/) to unify our usage of Nix with Terraform, so that contributors only have to learn the Nix expression language rather than both Nix expressions and the Terraform DSL. Finally, the MongoDB servers we deploy on EC2 will run [NixOS](https://nixos.org/), a Linux distribution powered by the Nix package manager, whose entire state can be represented in one config file. Any configuration changes are executed with a rolling upgrade that rolls back if failed.

This may seem like just an esoteric toy, but using Nix(OS) secures many guarantees for a project. We can rely on reproducible deployments, so deploying to a new environment called `staging` (in addition to `dev` and `prod`) would be little more manual effort than making a new Git branch. New contributors only have to install Nix on their system to start developing, and then Nix will handle getting the right Rust version (and associated tooling) and making a development shell to work in. This eliminates any confusion about needing certain dependency versions or programs running differently on MacOS vs Linux, etc.

## Resources

The following is a list of resources that I've used while setting up the infrastructure on this project.
- [You don't need that bastion host](https://medium.com/@henriksylvesterpedersen/you-dont-need-that-bastion-host-cd1b1717a9e7): Blog post describing how to secure AWS EC2 machines in a public subnet rather than routing SSH through a "bastion host"
- [Deploying NixOS using Terraform](https://nix.dev/tutorials/deploying-nixos-using-terraform)

## Alternatives

The following is my notes on several alternative data storage solutions we have considered and not used thus far.

- [ArangoDB](https://www.arangodb.com/): I have considered switching to ArangoDB because it is multi-model, natively supporting both nested document structures like MongoDB does, and graph relations, unique to this type of database. This could make modeling community contributions, collaboration, and word relationships easier than with MongoDB or Postgresql. ArangoDB does have less userbase, but it is very straightforward to learn once you understand MongoDB and are comfortable with JSON. It uses its own query language, AQL, which is pretty similar to SQL but using JSON, branching constructs familiar from JavaScript, and native graph traversal queries. This is more powerful than MongoDB's queries and aggregations, but may have slightly more learning curve. Schemas are supported, using standard JSON schema. [Rust ODM for ArangoDB](https://docs.rs/aragog/0.12.0/aragog/). [NixOS service example](https://discourse.nixos.org/t/arangodb-installation-and-how-to/2105/3)
- [PostgreSQL](https://www.postgresql.org/): The most popular open-source database, built on SQL. It is relational, which also means that it favors a flat structure with many tables that refer to each-other. Nested structures, especially of arbitrary depth, are more difficult to model in this system. JSON fields are supported, but they are second-class and require special handling to query and update. Schema management is required, and table fields have stricter requirements than in MongoDB. Since we're routing all DB management through Rust, we can rely on that code to enforce type safety and consistency, especially since that's where data migrations will run from anyway. NoSQL makes minor type changes like field additions and removals fairly trivial by obviating the need for an explicit migration, whereas PostgreSQL would need explicit migration for any/all data model changes. [ORM for Rust](https://diesel.rs/)
- [BaseX](https://basex.org/): XML database engine and associated tooling. This choice would only make sense if we are using XML across the stack, because it otherwise doesn't fit well into other DB models. One queries a BaseX instance using XQuery, which is great if you're already using XQuery for manipulating XML documents. Validates everything with XML schemas, which again is fantastic if that's already part of your stack. Starting a new project that will need to deal with various kinds of user data, it made more sense to go with a more established database platform that has better library support from modern programmatic tooling, like Rust, GraphQL, and JavaScript.