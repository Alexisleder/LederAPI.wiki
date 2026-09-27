# LederAPI

LederAPI is the public Java contract for addons that integrate with
LederProtections. It contains interfaces, immutable snapshots, Bukkit events
and command-extension contracts; it is **not a server plugin**.

LederProtections provides the implementation at runtime through Bukkit's
`ServicesManager`. Addons must not cast private classes, copy the API classes,
or shade this API into their own jar.

## Current release

| Item | Version / value |
|---|---|
| API contract | `1.0` (`LederProtectionsApi.API_VERSION`) |
| Maven artifact | `com.alexisleder:lederprotections-api:1.0.0` |
| License | Apache-2.0 |
| Runtime provider | LederProtections `1.4.1` or a compatible release |

The API contract and Maven artifact versions are independent of the private
LederProtections plugin version. LederProtections `1.4.1` does not change the
API `1.0` contract.

## Start here

1. Follow [[Getting Started]] to build and consume the compile-only artifact.
2. Read [[API Reference]] for access checks, safe locations and snapshots.
3. Use [[Lifecycle Events]] to track persisted changes.
4. Use [[Command Extensions]] to add a subcommand below `/p`.
5. Check [[Compatibility and Versioning]] before supporting a new API contract.

## Repository and source

- Source repository: [Alexisleder/LederAPI](https://github.com/Alexisleder/LederAPI)
- API module: `lederprotections-api`
- Main interface: `com.alexisleder.lederprotections.api.LederProtectionsApi`
- Integration examples: [[Getting Started]] and [[API Reference]].

## Design and safety guarantees

- Public snapshots do not expose LederProtections persistence or WorldGuard
  internals and copy mutable collections.
- API operations are synchronous and must run on the server's main thread.
- Invalid players, locations, absent protections and unavailable chunks fail
  safely; API queries do not load chunks as a side effect.
- API action checks are silent. The addon owns its user-facing messages and
  must check access before mutating inventories or blocks.
- `BLOCKED` takes precedence over administrator membership for member-only
  addon features; the rule-engine bypass permission never grants API roles.
