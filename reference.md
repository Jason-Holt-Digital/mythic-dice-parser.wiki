# Reference

Use these pages for the current configuration and public data contract. They describe the checked-in source, not generated API documentation or older README JSON examples.

- [Configuration](reference--configuration): SDK, analyzer, RNG, limits, global state, and automation controls.
- [Data models](reference--data-models): exported types, fields, enums, equality, and serialization.
- [Dependencies](reference--dependencies): direct package constraints and tooling roles.
- [Systems](systems): implementation flows behind the public contract.
- [Maintainers](maintainers): historical subsystem contacts, not formal ownership.

`pubspec.yaml` defines the package identity; `lib/mythic_dice_parser.dart` defines exports. Implementation-only AST classes and the statistics accumulator are not exported through that barrel.
