# Configuration

## Table of Content
* [Environment Variables](#Environment-Variables)
* [app.toml Application Configuration Files](#apptoml-application-configuration-files)
  * [Build Inputs](#Build-Inputs)
  * [Build Outputs](#Build-Outputs)
* [PostgreSQL Database Setup](#postgresql-database-setup)


***


## Environment Variables
Baur supports to overwrite certain settings via environment variables.
Environment variables always have the highest precedence and overwrite other
settings.
The following environment variables are supported:

- `BAUR_POSTGRESQL_URL` - set the PostgreSQL URL for the baur database
- `BAUR_DOCKER_USERNAME`, `BAUR_DOCKER_PASSWORD` - authentication data for
                                                   Docker image uploads to a
                                                   Docker registry data
- `DOCKER_HOST`
- `DOCKER_API_VERSION`
- `DOCKER_CERT_PATH`
- `DOCKER_TLS_VERIFY`
- `AWS_REGION`
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- further aws S3 environment described at <https://docs.aws.amazon.com/cli/latest/userguide/cli-environment.html>

## `.app.toml` Application Configuration Files
`.app.toml` template configuration files can be created by running the command:
```
baur init app
```

###  Build command
Specifies the command that is run in the application directory to produce the
build outputs.
It's advisable that the command is building the application in a container that
is uniquely identified in a file and that this command is specified as build
input.
If something in the build environment changes the reference to the container
changes in the tracked input files, therefore baur detects a change and builds
the application.

### Build Inputs
To enable baur to reliably detect if an application needs to be rebuild, it
tracks all influencing factors as build inputs.
Things that can change the output of an build can be e.g.:
- build flags change
- source file change,
- the build tools change (e.g. update to a newer gcc version),
- a docker image changes that is used to build the application

It's important that the list of build inputs and outputs is complete. Otherwise
it happens that baur won't rebuild an application despite it changed.

Build Inputs must be configured per application in the `app.toml` file with the
following directives

#### `[Build.Input.GitFiles]`
It's the preferred way to specify input files:
- it's faster for large directories then `[Build.Input.Files]`,
- it ignores untracked files like temporary build files that are in the
    repository and probably not affect the build result,

The baur repository has to be part of a checked out git repository to work.

It's `paths` parameter accepts a list git path patterns that are relative to the
application directory.
It only matches files that are tracked by the git repository, untracked files
are ignored. Modified tracked files are considered.

#### `[Build.Input.Files]`
The section has a `paths` parameter that accepts a list of glob paths to source
files.

To make it easier to track changes in the build environment it's advised to
build application in docker containers via a build script, reference the image
by it's digest in the script and add the build-script as build input.

#### `[Build.Input.GolangSources]`
Allows to add Golang applications as inputs.
The `paths` parameters take a list of paths to directories relative to the
application directory.
In every directory `.go` files are discovered and the files they depend on.
Imports in the `.go` files are evaluated, resolved to files and tracked as build
inputs.
Go test files and imports belong to the Golang stdlib are ignored.

To be able to resolve the imports either the `GOPATH` environment variable must
be set correctly or alternatively the `go_path` parameter in the config section
must be set to the `GOPATH`. The `go_path` expects a path relative to the
application directory.

### Build Outputs
Build outputs are the results that are produced by a build. They can be
described in the `[Build.Output]` section.
Baur supports to upload build results to S3 and docker images to a remote docker
repository.

The `dest_file` parameter in the `[Build.Output.File.S3Upload]` sections and the
`tag` parameter of `[Build.Output.DockerImage.RegistryUpload]` sections support
variables in their values.
The variables are replaced by baur during runtime.

The following variables are supported:
- `$APPNAME` - is replaced with the name of the application
- `$UUID` - is replaced with a generated UUID
- `$GITCOMMIT` - is replaced with the current Git commit ID.
                 The `.baur.toml` file must be part of a git repository and the
                 `git` command must be in one of the directories in the `$PATH`
                 environment variable.

#### Docker Images
Authentication information for output repositories are either read from the
environment variables `BAUR_DOCKER_USERNAME` and `BAUR_DOCKER_PASSWORD` or read
from a Docker config file.
The following files are checked in the order listed:
- `$DOCKER_CONFIG/config.json` if the `$DOCKER_CONFIG` environment variable is set
- `$HOME/.docker/config.json`
- `$HOME/.dockercfg`

#### S3
S3 configuration parameters are the same then for the aws CLI tool.
See <https://docs.aws.amazon.com/cli/latest/userguide/cli-environment.html>.

## PostgreSQL Database Setup
## Read-Only access for developers, Write Access from CI
Allow your developers to use baur to get information about past builds but
only allow to records new build records from your CI environment, create 2
PostgreSQL roles:
- one with read/write access to all tables, with this user builds are done and
  stored in the database in your CI environment, in your CI environment
  the `BAUR_POSTGRESQL_URL` environment variable is set to the user with
  read/write access
- one with read-only access, this user is used when the developers use baur to
  query information from the database, the URL with authentication data could be
  set in your `.baur.toml` file

## Securing your PostgreSQL server
Access to your PostgreSQL server can be secured by:
- Using a secure authentication method
  <https://www.postgresql.org/docs/8.3/auth-methods.html>
- Using SSL connection encryption <https://www.postgresql.org/docs/9.5/ssl-tcp.html>
- Limiting access to specific IP-Ranges in your firewall
- Using a VPN or SSH Tunnel to access your PostgreSQL database
  <https://www.postgresql.org/docs/9.5/ssh-tunnels.html>
