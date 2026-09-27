# Command Extensions

Addons can register a subcommand below LederProtections' `/p` command without
intercepting chat or `PlayerCommandPreprocessEvent`.

```java
api.getCommandExtensions().register(this, "fly", new ProtectionCommandExtension() {
    @Override
    public boolean canExecute(CommandSender sender) {
        return sender.hasPermission("lederfly.use");
    }

    @Override
    public void execute(CommandSender sender, String label, List<String> arguments) {
        openFlightMenu(sender);
    }

    @Override
    public List<String> tabComplete(CommandSender sender, String label, List<String> arguments) {
        return List.of("buy", "toggle");
    }
});
```

For `/p fly buy`, `arguments` contains only `buy`. `label` preserves the root
alias entered by the user. `canExecute` is the addon's responsibility and
controls visibility/execution and delegated completion.

The registry rejects invalid or reserved built-in names and duplicate
ownership. Names are not replaceable by addons. Unregister explicitly with
`unregister(owner, name)` or remove all of an addon's commands with
`unregisterAll(owner)`. Registrations owned by a plugin are automatically
removed when that plugin is disabled. Register/unregister on the main thread.
