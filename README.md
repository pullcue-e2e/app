# The test repository

Pull requests opened by the end-to-end tests. Nothing here matters, and everything here may be closed or deleted.

`main` needs one approving review and the `required` check to merge. A push to a pull request dismisses its approvals.

To make a check fail, add one of these files in a pull request:

| File | Fails | Use it to test |
|---|---|---|
| `FAIL_REQUIRED` | The `required` job of `ci` | A required check failing. The pull request cannot merge while it exists |
| `FAIL_OPTIONAL` | The `optional` job of `ci` | A check that is not required failing |
| `FAIL_AFTER_MERGE` | The `deploy` job of `post-merge`, which runs only on `main` | A workflow failing after the pull request merges |

Remove `FAIL_AFTER_MERGE` again in a later pull request, or every later merge fails too.
