---
lang: en-US
title: CLI Reference
description: Command Line Interface for VideoCMS
---

# CLI Reference

The Docker image contains the CLI at `/app/main.bin`. To see the available commands for the Compose service named `videocms`, run:

```sh
docker compose exec videocms /app/main.bin help
```

Replace `help` with the command you want to run. If you built the executable from source using the [Developer Guide](../development/guide.md), substitute the path to your binary, such as `./videocms`.

## Commands

| Command | Behavior |
| --- | --- |
| `serve:main` | Starts the HTTP server and background services. The Docker image runs this command at startup. |
| `config` | Loads the startup environment and database settings, then prints the effective configuration as JSON. The output contains secrets, including signing keys. |
| `create:user` | Prompts for a username, a hidden password, and whether the user is an admin. Use `yes` for an administrator or `no` for a regular user. Run it in an interactive terminal. |
| `delete:user` | Prompts for the exact username and deletes the account record. Use the dashboard's password reset action to keep the existing account and its ownership. |
| `help`, `--help` | Show available commands. For command help, place `--help` after the command. |
| `version`, `--version` | Show the version embedded in the binary. |

To create a user interactively:

```sh
docker compose exec videocms /app/main.bin create:user
```

See [User Management](../guide/user-management.md) for dashboard account creation and password resets.
