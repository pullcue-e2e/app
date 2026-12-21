# The test repository

Pull requests opened by the end-to-end tests. Nothing here matters, and everything here may be closed or deleted.

`main` needs one approving review and the `required` check to merge. A push to a pull request dismisses its approvals.

The branch `two-teams` needs the same, and an approval from each code owner. Its `.github/CODEOWNERS` gives `one/` to one team and `two/` to another, so a pull request into it that changes a file in each asks both teams for a review.

To make a check fail, add one of these files in a pull request:

| File | Fails | Use it to test |
|---|---|---|
| `FAIL_REQUIRED` | The `required` job of `ci` | A required check failing. The pull request cannot merge while it exists |
| `FAIL_OPTIONAL` | The `optional` job of `ci` | A check that is not required failing |
| `FAIL_AFTER_MERGE` | The `deploy` job of `post-merge`, which runs only on `main` | A workflow failing after the pull request merges |

A pull request opened with the file `ADD_WONTFIX` gets the label `wontfix` from the `label` workflow, some seconds later. Never merge that file.

Remove `FAIL_AFTER_MERGE` again in a later pull request, or every later merge fails too.
