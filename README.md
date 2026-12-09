# Daikoku remote catalog test fixtures

This repository is read by the end-to-end tests of [Daikoku](https://github.com/MAIF/daikoku), the
developer portal of Otoroshi. Its files are a remote catalog: the tests load them through the GitHub
source of a catalog, the way a tenant would.

## Why it exists

Daikoku can deploy teams, APIs, usage plans and API keys from files kept in a Git repository. With
the **One folder per team** option, a repository is shared by several teams: each team declares its
entities in its own folder under `teams/`, and Daikoku refuses an entity that belongs to another
team. With **Folders named after the team**, that folder carries the readable id of the team instead
of its technical id.

Checking this behaviour needs a real repository read through the real GitHub API. This one exists
only for that purpose.

## Do not modify

- Every file, folder, branch and value here is expected by a test. Renaming a folder, changing an id
  or reformatting a file breaks the Daikoku build.
- Change this repository only together with the Daikoku pull request that changes the tests, and
  link the two.
- This is not a template to copy. For examples of catalog files, see the
  [Daikoku documentation](https://maif.github.io/daikoku/docs/usages/tenantusage/remote-catalogs/files).

## Used by

- `daikoku/javascript/tests/specs-local/remote-catalogs.spec.ts` in MAIF/daikoku
