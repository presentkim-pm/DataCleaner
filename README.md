# DataCleaner

A small tool plugin that removes empty plugin data folders. It runs on server start and provides a `/dataclean` command to do the same on demand. It does nothing when the legacy data folder setting (`plugins.legacy-data-dir`) is enabled.

> [!WARNING]
> This project is archived and no longer maintained.
>
> **Reason:** It was replaced by the Composer library `presentkim-pm/remove-plugin-data-folder`.
>
> **Replacement:** the Composer library `presentkim-pm/remove-plugin-data-folder`.
>
> It targets the old PocketMine-MP API 3.0.0 (see `plugin.yml`) and will not work on axolotl-pm/PocketMine-MP 5.51.

## License

Licensed under the MIT License. See [LICENSE](LICENSE).
