## Project management
For now we try to leverage GitHub milestones and issues as much as possible. We don't use a Kanban board or any other project management tools.

### Branching and merging strategy
We follow [GitHub Flow](https://guides.github.com/introduction/flow/). Members of the Hollowverse organization can create and push branches up and open PRs. Others can fork and send PRs.

`master` is a protected branch. Before any PR is merged to it, the PR has to be reviewed by one other person and it has to pass the CI tests. Once a PR is merged to `master`, it is automatically deployed to production.

### Working on an issue
When a developer starts working on an issue, they assign the issue to themselves. As soon as they have any changes the developer will open a PR to announce that they've started working on the issue. The PR message usually contains a link such as "Closes #323", which creates a cross-reference between the PR and the issue. The PR message may also include a description of the planned solution.

PRs that are work-in-progress will have a the `work-in-progress` label on them. When the PR is ready to merge, the `work-in-progress` label is removed.

The PR may contain commit messages that can be helpful for seeing progress and for reviewing the changes on the PR.

## Next steps
Now that you are familiar with the contribution workflow for Hollowverse, you are ready to start your first PR!

Follow the guides to get started with the development of the web app and API:

* [Web App Development](../Web-App-Development)
* [API Development](../API-Development)