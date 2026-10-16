# Definition of Done

A user story is **done** when its own acceptance criteria are met **and** every item below is true. This applies to all stories in the Product Backlog.

- Code is reviewed and approved by a teammate in a pull request into `develop`. No direct pushes and no forced pushes to `develop` or `main`.
- Unit tests for the new behavior are written and passing, and the automated checks on the pull request pass.
- The code is deployed to the **Integration** instance from `develop` and tested there.
- Every acceptance criterion has been shown to the Product Owner on the Integration instance.
- No known critical bugs remain open against the story.
- The wiki is updated if the design changed.

"It works on my machine" does not count. If it does not work on the deployed instance, it is not done.

## Sprint release

At the end of the sprint the Scrum Master and team merge `develop` into `main`. The release is tagged with a name that matches the ZenHub sprint milestone and deployed to the **Production** instance. The Sprint Demo is run only against Production.

## How this fits with acceptance criteria

- **Acceptance criteria** are specific to one story. They say what that feature must do.
- **The Definition of Done** is the same for every story. It says what quality bar all work must meet.

A story that meets its acceptance criteria but is not reviewed, tested, or deployed to Integration is not done.
