# Review Policy

- Every implementation must produce a review diff.
- Store review diffs in `diffs/`.
- Determine the next available diff number before creating a new diff.
- Do not commit before approval.
- Do not push before commit.
- After a successful commit, update the diff status to `Approved` and add `Commit: <hash>`.
