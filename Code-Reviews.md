## External Resources
- [Google's guide to code reviews](https://google.github.io/eng-practices/review/)

## Authoring a Pull Request
1. Push your code to a non-main branch named after your changes, like `fix-audio-player-loading` or `add-backend-docs`
2. Create a new pull request in GitHub
3. If there's a Jira ticket associated with your work, add it to the PR title. For example, `[DP-111] Enable PostCSS auto-prefixing`
4. Describe the changes in the PR body
   - Include screenshots of front-end changes, or at least instructions for how to verify changed functionality in the preview deployment. For example, "go to page X and click button Y to see the new feature".
5. Request a review from at least one other team member
   - Acknowledge all comments on your PRs as you read them.
     A response is best, but even a simple emoji reaction is *way* better than nothing.
   - If you don't understand a comment, respond with a question.
   - Always format your code before requesting a review.
     Having to comment about white-space and formatting is a waste of your reviewers time. [prettier](https://prettier.io/) for TypeScript, [rustfmt](https://github.com/rust-lang/rustfmt) for Rust.

## Reviewing Pull Requests
1. Respond to requests for review or review comments within 1-2 days. If you cannot, let the PR author know when you'll get to it.
1. Look through the code on GitHub or check out the branch locally
2. Make sure it works as expected
   - If changes are front-end only, evaluate the preview deployment.
      Click the "Details" button for the last check at the bottom of the PR.
      <img width="857" alt="Screen Shot 2022-06-22 at 12 32 30 PM" src="https://user-images.githubusercontent.com/3489148/175121119-21b0d5f1-effb-47d0-a6a9-0f2adca571a5.png">
   - If the PR includes back-end changes, check out the branch locally and run the full stack (`dev-database`, `dev-graphql`, `dev-website`)
3. Review the code itself for best practices and coverage of edge cases
4. Leave comments on the PR and cycle through the previous steps as new changes address your comments
5. Approve the PR once you feel like all actionable feedback has been addressed
