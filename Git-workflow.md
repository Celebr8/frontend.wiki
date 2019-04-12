# General git workflow

1. Issues, PRs and branches will always be named using imperative present (ex. "Add a time field to booking process")
2. Improvements and new features will initially be created as issues in the "backlog" column of the project.
3. Urgents task can be added directly to the "Next" column.
4. For each launches, selected issues will be added to the "Next" columns. A milestone with those issues will be created as well.
5. Each issue will be worked on a branch. The branch will be named with the name of the issue, in low caps, hyphenated (ex. `add-a-time-field-to-booking`).
6. Two branches will be constantly connected to a server: `master` - the main website, and `staging` - 