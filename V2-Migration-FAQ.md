# Queso Queue Plus V2 Migration FAQ

## Why am I here?

With commit [5a49916](https://github.com/ToransuShoujo/quesoqueue_plus/commit/5a49916a0801b3778ca8f237b620e5d0e70819dc), Queso Queue Plus significantly changed its save format, and while this change does simplify the operation of the Docker container, it does require some manual effort to migrate. You've been directed here because you've upgraded to a version of the container newer than this commit and have not set up the container properly for the migration.

## How do I migrate?

Migrating is simple:

1. Back up your existing `config` directory
2. Add a new bind mount to your config to mount the new `data` directory (e.g. `- ${PWD}/data:/srv/queso/data`)
3. Start the container once with both the `config` and `data` directories mounted to let the bot migrate itself (`docker compose up` without -d)
4. Stop the container
5. Remove the bind mount for the `config` directory from your Compose file
6. Start the container again

The bot and the container will automatically copy files as necessary, as well as creating the new save file based on three of the existing files.

## What if the process goes wrong?

If you run into any errors with this process, please [open an issue](https://github.com/demize/quesoqueue_docker/issues/new) and we'll try to sort you out. If your migration fails but you need to keep using the bot, please change your image to `demize/quesoqueue:dev-8c8420a` and restore your backed up config while we get back to you.

## Will I need to migrate again?

Potentially, if upstream adds new breaking changes. However, with the introduction of the data directory, future changes should be somewhat less likely to break the container.