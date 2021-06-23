## Branching Model and Deployments
1. Each feature, bug fix, or change is built on a feature branch starting at `main`.
2. When the changes are ready for review, make a Pull Request into the `main` branch.
3. Several checks will run to confirm that the branch hasn't broken everything, and a front-end preview of the branch will be deployed.
4. Once the PR has been reviewed, merge it with a merge commit into `main`
5. Each merge into `main` will deploy all infrastructure and code changes to `https://dev.dailp.northeastern.edu`
6. Once the code in `main` is ready for production, make a GitHub release. Choose a version of this format `v1.0.0` following [Semantic Versioning](https://semver.org/) that increments on the previous release version. In the description, outline major changes since the last release.
7. Once the release is published, the development deployment will be promoted to production at `https://dailp.northeastern.edu`.

## Updated a Manuscript?

Maintainers can trigger a new deploy of our data [here](https://github.com/NEU-DSG/dailp-encoding/actions/workflows/migrate-data.yml) and click "Run workflow". This process pulls in all of our annotated spreadsheets, puts them into our database and converts them to TEI. Then, the new data is published on the website. This process also happens automatically every time a code change is made on the `main` branch.