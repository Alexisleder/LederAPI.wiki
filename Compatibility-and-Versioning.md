# Compatibility and Versioning

## Independent versions

- Maven artifact: `com.alexisleder:lederprotections-api:1.0.0`.
- Runtime contract: `LederProtectionsApi.API_VERSION`, currently `1.0`.
- LederProtections plugin version: evolves independently; plugin `1.4.1` keeps
  the API `1.0` contract.

Check `API_VERSION` at runtime before enabling integration-specific behavior.
Do not infer API compatibility solely from the plugin's version string.

## Platform compatibility

The public API is compiled against Bukkit/Spigot types only. The current source
matrix is verified with Spigot API 1.21.1 and Java 21, and Spigot API 26.3 and
Java 25. Use a Bukkit API artifact and runtime WorldEdit/WorldGuard versions
that match the target Minecraft server.

The default artifact targets Java 21. Minecraft 26.1+ servers and their
matching current WorldEdit/WorldGuard builds require Java 25. Folia is not
currently supported by LederProtections.

## License and packaging

LederAPI is licensed under Apache-2.0. The API is provided by LederProtections
at runtime; do not shade or relocate it in an addon. Maven Local is the current
consumption path until a public Maven repository is selected.
