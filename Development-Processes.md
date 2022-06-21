We want to be organized as a team and maintain high communication, visibility, and review in our work. We draw from some values of [Agile](https://www.atlassian.com/agile/project-management/project-management-intro), [Scrum](https://www.atlassian.com/agile/scrum), and common practice in [Human-Computer Interaction](https://en.wikipedia.org/wiki/Human%E2%80%93computer_interaction#Design) research.

## Development Process

### Writing Code
- Always run the relevant code formatter on your changes before committing them. TypeScript = `prettier`, Rust = `rustfmt`/`cargo fmt`, SQL = `sqlfluff`

### Design

1. :pushpin: Define your broad goal with a paragraph including:
   + What is your solution?
   + Who is it for?
   + How does it compare to existing solutions?
2. :pencil: Elaborate your ideas as a functional specification, which includes non-functional requirements, user stories, user personas, functional requirements, and any other details that help you define the specifics of the problem and solution.
   This document becomes the source of perspective that you should frequently refer to, asking questions like: Am I meeting the needs of all relevant users?
3. :art: Draft a prototype, ideally on paper, which focuses on experience and layout while ignoring aesthetics and graphic design.
   It's easier to suspend disbelief on paper, but primitive greyscale digital drawings work too.
4. :recycle: Continuously evaluate your designs according to common design heuristics, for example [Nielsen's heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/).
5. :construction: Conduct usability evaluations where users in your target audience click/tap/navigate through your experience, talking through what they are doing. Conducting these evaluations effectively and ethically is a separate topic of discussion.
   Evaluate your designs with users early and often. You will never be completely confident in your design, especially without external feedback, so don't be afraid to share designs that you know have issues.
6. :recycle: Repeat steps 3 through 5, iterating on your design in increasingly higher fidelity: paper drawings -> digital greyscale drawings -> interactive prototype built with static images (e.g. PowerPoint) -> actual implementation.
7. :pencil: Document the changes made from each iteration to the next with justification and reference to some stage of evaluation or review.
8. :tada: Once pieces of the design are solidified by sticking around for several iterations, those pieces are handed off for implementation. Ideally, continue to iterate on the design alongside implementation.

### Implementation

1. :twisted_rightwards_arrows: Each feature, bug fix, or change is built on a feature branch starting at `main`.
2. :gift: When the changes are ready for review, make a Pull Request into the `main` branch.
3. :heavy_check_mark: Several checks will run to confirm that the branch hasn't broken everything, and a front-end preview of the branch will be deployed.
4. :tada: Once the PR has been reviewed and approved, merge it with a merge commit into `main`
5. :rocket: Each merge into `main` will deploy all infrastructure and code changes to `https://dev.dailp.northeastern.edu`
6. :arrow_up: Once the code in `main` is ready for production, make a GitHub release. Choose a version of this format `v1.0.0` following [Semantic Versioning](https://semver.org/) that increments on the previous release version. In the description, outline major changes since the last release.
7. :rocket: Once the release is published, the development deployment will be promoted to production at `https://dailp.northeastern.edu`.

### Creating a Pull Request
1. Push your code to a non-main branch, like `some-cool-feature`
2. Create a new pull request in GitHub
3. If there's a Jira ticket associated with your work, add it to the PR title. For example, `[DP-111] Enable PostCSS auto-prefixing`
4. Describe the changes in the PR body and add screenshots if applicable

### Reviewing Code
1. Look through the code on GitHub or locally
2. If changes are front-end only, evaluate the preview deployment
3. If the PR includes back-end changes, check out the branch locally
4. Run the full stack locally against this new branch
5. Check all changed features and compare against the goal for the ticket
6. Leave comments on the PR
7. Approve the PR once you feel like all actionable feedback has been addressed

### Code Review Expectations
- Acknowledge all comments on your PRs as you read them.
  A response is best, but even a simple emoji reaction is *way* better than nothing.
- Respond to requests for review or review comments within 1-2 days. If you _cannot_, let the PR author know when you'll get to it.
- If you don't understand a comment, respond with a question.
- Always format your code before requesting a review.
  Having to comment about white-space and formatting is a waste of your reviewers time. [prettier](https://prettier.io/) for TypeScript, [rustfmt](https://github.com/rust-lang/rustfmt) for Rust.
- Include screenshots of front-end changes, or at least instructions for how to verify changed functionality in the preview deployment. For example, "go to page X and click button Y to see the new feature".
- If you come to a conclusion about some code review in a live conversation, try to briefly record the outcome on GitHub.

## Monthly Project Planning

Disclaimer: This is an ideal and not exactly what we do right now.

Project planning meetings should be about once a month.

1. :pushpin: Identify goals and stakeholders for each major goal
2. :pencil: Describe each goal with a broad paragraph
3. :gear: Collect a rough estimate of effort from every team member that will be involved in achieving this goal
4. :calendar: If possible, define either an ideal deadline or total number of weeks based on an aggregate of the team estimates
5. :pick: For the current goal to work on, meet as a team to outline more granular tasks to meet the goal. These may still be pretty broad to be broken down later. Each task should be associated with one or more specific goals, such that when all tasks associated with a goal are complete, then the goal is considered achieved.

## Weekly Meeting

Disclaimer: This is an ideal and not exactly what we do right now.
We could follow this process at every team meeting to keep all tasks up to date.

### Work Done

This process is an enhancement of our current practice of giving updates from a rolling agenda. Here, each update must have an associated task tracked for the whole team to see its progress.

1. :clipboard: View the current project board
2. :arrow_up: Go through each task that's newly done, in review, or in progress.
   For each one, the assigned team member should give an update on where they're at with it.
3. :paperclip: If a task needs a reviewer, assign one now.
4. :pick: If a task hasn't changed status in the past week, consider breaking it into multiple smaller tasks.
5. :tada: Make final changes to the status of the past week's tasks.

### Planning

This process augments the end of our team meetings where we discuss what's next. Ideally, everything that anyone is working on is explicitly tracked for us all to see.

1. :clipboard: View the backlog of tasks associated with the currently in-progress goals.
2. :sparkles: Ask every team member what they'd like to work on this week, pulling those tasks into `UP NEXT`. Aim to only pull new tasks into `UP NEXT` at the weekly planning meeting.
3. :art: If anyone wants to explore something new, make a new task for it.
3. :pick: If any of these tasks are still nebulous or would take longer than a week, break them down into multiple more granular tasks.
4. :paperclip: Assign every task in the project board. Even if we don't know who will work on it, we can assign an initial point of contact who will look into the issue and reassign if needed.


## Review

We follow this process as needed for every task where review is possible.

1. :stop_sign: When you feel finished or stuck on a task that you're assigned to, put it in review.
2. :construction: Ask someone on the team to review your work that you think will give helpful constructive feedback or assistance.
3. :paperclip: Assign them as reviewer to your task, and provide any links or details needed for review with the item itself.
   This is better than sending it directly to your reviewer because you may need to call someone else in for assistance, or it may be helpful for management purposes to understand what resources connect to a particular task.
4. :tada: Once they have reviewed your work, decide whether the task is now finished or needs more work.
   If it requires more work, put it back in progress and keep going.
   If it's finished, put it in done and move on to another task.

## Updated a Manuscript?

Maintainers can trigger a new deploy of our data [here](https://github.com/NEU-DSG/dailp-encoding/actions/workflows/migrate-data.yml) and click "Run workflow". This process pulls in all of our annotated spreadsheets, puts them into our database and converts them to TEI. Then, the new data is published on the website. This process also happens automatically every time a code change is made on the `main` branch.