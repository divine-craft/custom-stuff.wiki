# Depending on the API

In order to depend on CustomStuff from Bukkit's perspective the plugin should simply depend on `CustomStuff` plugin.
This can be done by adding `CustomStuff` to its `depend` list in `plugin.yml`.

# Getting API members

There are two ways to get required API members at runtime:

## Getting `PendingService` at plugin startup

This is a recommended method and the only way to register your own custom objects.

In order for this method to work the plugin should be loaded at server startup which can be done by adding `load: STARTUP` to its `plugin.yml`.

```java
@Override
public void onLoad() {
    try (val loading = getServer().getServicesManager().load(BukkitLoadingCustomStuff.class).request(this)) {
        // (1)
        loading.onceReady(customStuff -> { /* (2) */ });
    }
}
```

Section `(1)` is the one in which you should register your custom objects using `loading` object.

Section `(2)` gives you access to the very `CustomStuff` class member (via `customStuff` lambda parameter in the example) which may come in handy for getting its members.

> Note that `request(this)` returns an `AutoCloseable` `PendingService` which **must** be closed on plugin's startup. It may be closed on plugin's `onEnable()` however in most cases everything can be done in `onLoad()`.

## Getting `CustomStuff` object directly after startup

This is a less flexible method which simply allows getting the API instance after everything has been initialized.

```java
server.getServicesManager().load(CustomStuff.class);
```

where `server` is the the running server's instance (for example the one returned by `Plugin#getServer()`).

> Note that `load(CustomStuff.class)` will return `null` if CustomStuff has not yet been initialized.