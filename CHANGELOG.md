# Changelog

All notable changes to deckard are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/). Before 1.0, minor versions may
change the stream format and the Ruby API.

## [Unreleased]

## [0.6.1] - 2026-12-08

### Fixed

- Loading no longer calls the column method Rails 8.2 deprecates
  (`auto_populated?`) when the replacement is available, so applications that
  raise on deprecations can load on Rails 8.2. Rails deprecated it in
  [rails/rails@de7b8c8](https://github.com/rails/rails/commit/de7b8c8eed5573de435943a3b334147164135918),
  part of [rails/rails#48628](https://github.com/rails/rails/pull/48628).

## [0.6.0] - 2026-11-19

### Changed

- Dump, load, and plan commands now boot automatically from a Rails app root
  when `config/environment.rb` is present. See [application boot](docs/spec.md#62-requiring-the-application-environment).

## [0.4.1] - 2026-11-17

### Changed

- `natural_key` is now `match_by`, and `natural_keys` is now
  `match_each_model_by`. The names say what the declaration does: the
  destination matches an existing row by those attributes. There are no
  aliases for the old names. `--plan` output uses `match_by` in JSON and
  "match by" in text. The stream format is unchanged.
- Query a plain planned `has_many` once per batch of sibling records, not
  once per record. Siblings now come before their collections
  in the stream. Any other planned collection is still queried per record.

### Fixed

- Sync a primary key that is not auto-populated like any other field.
  Deckard dropped every primary key, so loading such a row failed.

## [0.3.1] - 2026-10-10

### Fixed

- Reject unknown names in `omit_associations` with a `ConfigurationError`,
  so a typo cannot silently leave an association included in a dump.

## [0.3.0] - 2026-09-30

### Added

- `natural_keys` inside a `replicate` block: one table of class name to
  attribute name or names, the short form for a reached class that only
  needs a natural key. `model "Name" do natural_key ... end` still works
  for an entry that also names associations or omissions.

### Changed

- A plan gives each class one natural key. Declaring it twice in the same
  plan is reported by validation as a `ConfigurationError`; before, the
  later declaration silently replaced the earlier one.

## [0.2.0] - 2026-09-30

### Changed

- A model's `replicate` block is the plan for dumps rooted at that model,
  and the only plan those dumps consult. `model "Name" do ... end` entries
  inside it say how each class the dump reaches is dumped and matched. A
  reached class's own block is not consulted, so there is nothing to merge
  and no precedence. Classes are named as strings, and an STI subclass
  follows its nearest declared ancestor's entry.
- A record reached only through `belongs_to` carries its row and its own
  dependencies, nothing it owns: the collections its entry names apply to
  the root and to records reached through `has_one` or a planned
  collection. A record dumped first as a dependency and reached later as
  owned, or as a later root, is walked then and written once.
- Natural keys travel in the stream. Each replicant is
  `[type, id, attributes, natural_key]`, the stream version is 2, and a
  load consults no plan on the destination.
- Plans are validated before a dump starts: every named class must be a
  loaded ActiveRecord model and every named association and attribute must
  exist. Problems are reported together as `ConfigurationError`. The
  executable eager loads the application (through Zeitwerk, when present)
  so every `replicate` block has run first.
- `natural_key` and `omit_fields` store attribute names as strings.
- When a natural key matches no destination row and the insert that follows
  fails, `InsertError` names the key that matched nothing.

### Added

- `deckard --plan MODEL [--format text|json]` prints the plan for dumps
  rooted at a model. `ModelConfig#to_h` builds it as data and
  `Deckard::PlanReport` renders it.
- `docs/traversal.md`: how a dump walks the graph, with a worked example.
- `bin/rspec`.

### Removed

- Per-dump options on `dump` (`associations:`, `omit_fields:`,
  `omit_associations:`). `dump(object)` and `dump_replicant(dumper)` are the
  whole API.
- Per-class configuration inheritance. Plans are keyed by root class name.
- `Deckard::UnsupportedAssociation`. A `has_and_belongs_to_many` or
  `has_many :through` association named by a plan is a
  `ConfigurationError` like any other plan problem.

## [0.1.0]

Initial development version: `-r`/`-d`/`-l` executable, versioned Marshal
stream, ActiveRecord dumping with automatic `belongs_to` and `has_one`
traversal, opt-in `has_many`, natural keys, field and association omission,
custom-object protocol, transactional loads.
