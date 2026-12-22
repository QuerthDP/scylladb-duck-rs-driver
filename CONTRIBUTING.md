# Contributing

## Commits

```
docs: add a README

The repository had no README, so a visitor could not tell what
the project is.

Say what the driver is, with links to Duckling and `cpp-rs-driver`,
and that it is an unofficial student project.
```

- **Title:** `<module>: <what changed>`, in lower case, without a full stop or backticks. The module is the part
  of the repository the change is in: `scylla_sys`, `scylla`, `docs`, `ci` or `repo` (layout and config).
- **Body:** wrapped at 72 columns, in two paragraphs. The first says what was wrong or missing, the second what
  the commit does about it, in the imperative. Don't list the changed files or name issues.
- **One logical change per commit.** Pull requests are rebase-merged, so each commit lands on `main` as it is
  and has to make sense on its own.

## Pull requests

```
The repository had no README, so a visitor could not tell what the project is.

This PR adds a README with:

- **Description:** what the driver is, with links to ScyllaDB, Duckling and `cpp-rs-driver`
- **Disclaimer:** an unofficial student project, not affiliated with or endorsed by ScyllaDB

Fixes: #1
```

- **Title:** `<module>: <what changed>`, in lower case, without a full stop or backticks. The module is the part
  of the repository the change is in: `scylla_sys`, `scylla`, `docs`, `ci` or `repo` (layout and config).
- **Description:** a short paragraph on why the change is needed, then a sentence such as "This PR adds:" followed
  by short bullet points under bold labels.
- **Scope:** describe only what the pull request contains. Don't list its commits or mention later work.
- **Issues:** end with `Fixes: #N` for each issue the pull request closes, or `Refs: #N` for each it is part of.
