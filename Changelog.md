### 2.1.0 (In Development)

- Thin client

### Pre-2.1.0

Prior to the [thin-client refactor](https://github.com/cbmi/cilantro/issues?milestone=4), Cilantro was a Django app which caused it to be less flexible as a general purpose set of client tools for consuming Serrano APIs. The goal of the refactor was drop this server-side and Django dependency completely and to focus on building modular JavaScript components that can be used even outside of the _default_ Cilantro workflows.

Being that this is a pure JavaScript library now, there are a few caveats when migrating.

- There is no Cilantro-specific data persistance
  - The `SiteConfiguration` and `UserPreferences` models have been removed
  - All configuration options are defined in JavaScript
- There is no longer a default UI (the Django templates have been removed)
  - Cilantro is designed to be _dropped in_ to an existing template and thus can be more easily integrated in existing HTML