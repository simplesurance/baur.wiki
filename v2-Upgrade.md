# Upgrading baur 0.20.x to baur 2.0

## Instructions

- Install baur 2.0
- Run `baur upgrade configs` to convert your configuration files to the new
  syntax
- Migrating the baur database from version 0.x is not supported.
  It is recommended to start with a new database from scratch. \
  After you created a new PostgreSQL database:
  - Ensure the `postgresql_url` setting in your `.baur.toml` file points to your
    new database
  - run ` baur init db`
- Optional: run `baur init bashcomp` to generate bashcompletion files

## Common Issues

- baur commands fail with: `resolving file inputs failed: PATH matched 0
  files` \
  It is likely that an Input File definition of the task specifies a path of a
  directory. \
  In version 0.x if a BuildInput.GitFiles path specified a directory, it
  resolved to all files in the directory recursively. \
  In baur 2.0 all input file patterns must match a file. \
  To match all files recursively in a directory the glob ** can be used.
