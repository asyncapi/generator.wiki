### What reviewer looks at during PR review

1. **PR Title**: Use a concise title that follows our [Conventional Commits](https://github.com/asyncapi/generator/blob/master/CONTRIBUTING.md#conventional-commits) guidelines and clearly summarizes the change.
> Note - In Generator, prepend `feat:` or `fix:` in PR title only when PATCH/MINOR release must be triggered.

2. **PR Description**: Clearly explain the problem being solved, summarize the changes made, and mention the related issue.
> Note - In Generator, we use [Maintainers Work board](https://github.com/orgs/asyncapi/projects/50) to track progress. Ensure the PR Description includes `Resolves #<issue-number>` or `Fixes #<issue-number>` this will automatically close the linked issue when the PR is merged and helps automate the maintainers workflow.