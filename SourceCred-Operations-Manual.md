Welcome to SourceCred! This Wiki explains how the project’s operations infrastructure is set up, how to contribute, and where to find things.

The SourceCred community uses:
- [Discord] for chat and video calls;
- [Discourse] forum for more comprehensive feature and proposal discussions;
- [GitHub] for code and task management. Key parts of the GitHub organization:
  - [`sourcecred/sourcecred`](/sourcecred/sourcecred): core SourceCred codebase;
  - [`sourcecred/docs`](/sourcecred/docs): website and documentation;
  - [`sourcecred/operations`](/sourcecred/operations): all meta-project & operational work, such as design files, task management across repos, etc.
  - [`sourcecred/example-instance`](/sourcecred/example-instance): template repository for starting a new SourceCred instance.

[Discord]: https://sourcecred.io/discord
[Discourse]: https://discourse.sourcecred.io/
[GitHub]: https://github.com/sourcecred/

## How We Use GitHub Projects & Issues

Our task management is slowly being set up and developed using GitHub Projects and Issues. A task can be a card on a Projects board, or an Issue in a specific repository. Existing Issues can be added to a Projects board, and cards on a board can be converted into Issues. The key distinction:

- Issues have a ticket number that can be referenced in code commits and comments within that repository;
- Issues can be assigned to a person, given a Label or Milestone
- Tasks (as cards on a Project board) cannot be referenced or assigned to a person.

We use [organization-wide Projects](/orgs/sourcecred/projects) for tracking tasks across multiple repositories, longer and ongoing projects, and for any tasks within the Operations repository (where this Wiki also lives).

We use repository-specific projects for milestone projects that have a release, e.g. this [`sourcecred/docs` project for Beta](/sourcecred/docs/projects/1).