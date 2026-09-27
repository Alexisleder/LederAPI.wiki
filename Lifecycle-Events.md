# Lifecycle Events

LederProtections publishes synchronous Bukkit events after persisted changes:

- `ProtectionCreatedEvent`
- `ProtectionChangedEvent`
- `ProtectionRemovedEvent`

Events are delivered on the next main-thread cycle after storage and indexes
are coherent. They are non-cancelable. Successful mutations that are rolled
back within the same cycle are coalesced and do not emit a false creation
event. An administrative `/lep sync` also publishes differences after it
successfully reloads persisted data.

Each event carries immutable protection snapshots. A change event includes
before/after values and change categories such as `ACCESS`, `BOUNDS`, `OWNER`
and `CO_OWNER_PERMISSIONS`; use `hasChange(...)` to filter work. A removal
event's snapshot remains useful after the repository entry is gone, including
for bounded safe-location searches.

```java
@EventHandler
public void onProtectionChanged(ProtectionChangedEvent event) {
    if (event.hasChange(ProtectionChangeType.ACCESS)
            || event.hasChange(ProtectionChangeType.BOUNDS)) {
        revalidateUsers(event.getProtection().id());
    }
}

@EventHandler
public void onProtectionRemoved(ProtectionRemovedEvent event) {
    deleteAddonSettings(event.getProtection().id());
}
```

Do not retain mutable world state from an event. Store the persistent
protection ID, then query a fresh snapshot when needed. API calls still belong
on the server's main thread.
