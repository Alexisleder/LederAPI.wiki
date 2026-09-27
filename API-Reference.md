# API Reference

The public entry point is `LederProtectionsApi`; obtain it from Bukkit's
`ServicesManager` as shown in [[Getting Started]]. All methods must run on the
server's main thread.

## Finding protections

```java
api.findProtectionAt(player.getLocation());
api.findProtectionById(protectionId);
```

Both return `Optional<ProtectionSnapshot>`. The persistent `snapshot.id()` is
the identity addons should store. A snapshot contains the display name, stone
type, owner UUID/name, co-owner/member/blocked UUID sets, bounds, stone
coordinates, optional teleport home and creation timestamp. Collections are
immutable copies; it does not expose persistence records or WorldGuard IDs.

`ProtectionBoundsSnapshot` exposes inclusive min/max coordinates, world name,
`contains(Location)` and `horizontalDistanceToBoundary(Location)`.

## Roles and member features

```java
api.getStoredRole(playerUuid, protectionId);       // persisted role only
api.getEffectiveRole(player, protectionId);        // connected player + LP admin
api.canUseMemberFeatures(player, protectionId);
api.canManageSettings(player, protectionId);
```

`getStoredRole` does not evaluate Bukkit permissions. `getEffectiveRole` only
uses `lederprotections.admin` for the API's `ADMIN` role; the technical
`lederprotections.bypass.rules` permission never grants membership or API
administration.

`BLOCKED` takes precedence over admin membership for
`canUseMemberFeatures`. `canManageSettings` permits admins and owners; a
co-owner needs the protection's existing permission to edit flags. These
semantics are intended for protection-aware addon features such as flight.

## Silent action checks

```java
boolean breakAllowed = api.canBreakBlock(player, block.getLocation());
boolean placeAllowed = api.canPlaceBlock(player, destination);
boolean interactionAllowed = api.canInteractWithBlock(player, block.getLocation());
boolean containerAllowed = api.canOpenContainer(player, block.getLocation());
```

Checks reuse LederProtections rules and per-protection overrides. They do not
send messages; the addon should provide its own denial feedback. Invalid
inputs, offline players and unloaded chunks fail closed, and checks do not
load chunks.

`canOpenContainer` is required before an addon reads, removes, transfers or
sells container contents. It uses the same material-specific rule as normal
container access (`chest-open`, `barrel-open`, `shulker-open` or
`container-open`). Validate before mutating an inventory or crediting currency.

`canInteractWithBlock` handles the supported doors, trapdoors, gates, buttons,
levers, pressure plates and containers. A valid loaded material not governed
by LederProtections is allowed.

## Bounds and safe locations

```java
api.contains(protectionId, location);
api.getHorizontalDistanceToBoundary(protectionId, location);

SafeLocationRequest request = new SafeLocationRequest(
        protectionId, preferredLocation, 2, 4, 6, true);
api.findSafeLocation(request);
```

`SafeLocationRequest` defensively copies the preferred Bukkit `Location` and
limits the horizontal inset/radius to 16 blocks and vertical search to 32
blocks. The API reuses safe-floor, body-space, hazard, height and containment
checks. It does not change blocks or teleport players. If no safe result can
be proven, the `Optional` is empty.

After a protection has been removed, use the overload that accepts the
`ProtectionSnapshot` carried by `ProtectionRemovedEvent`; the ID-only lookup
cannot find a deleted record. The snapshot is used only as bounded search
context and current world blocks are revalidated.
