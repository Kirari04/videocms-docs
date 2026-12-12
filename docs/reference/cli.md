---
lang: en-US
title: CLI Reference
description: Command Line Interface for VideoCMS
---

# CLI Reference

VideoCMS includes a Command Line Interface (CLI) to manage the application and perform administrative tasks.

If you are running VideoCMS with Docker, you can execute these commands inside the container:

```sh
docker compose exec videocms ./main.bin [command]
```


## Commands

### `serve:main`

Starts the main server, including the API, Web server, and background services (Encoding, Cleanup, Deletion, System Stats).

**Usage:**

```sh
videocms serve:main
```

### `config`

Prints the current configuration with secrets omitted.

**Usage:**

```sh
videocms config
```

### `create:user`

Prompts for a username, password and administrator access. Enter yes to create the first administrator. Passwords must contain at least eight characters and fit within 72 bytes.

**Usage:**

```sh
videocms create:user
```

### `delete:user`

Deletes an existing user.

**Usage:**

```sh
videocms delete:user
```

### `help`

Displays help information about available commands.

**Usage:**

```sh
videocms help
```
