### As a Maven Dependency
to reference this code in a maven project, add the following to your pom.xml

```
<dependency>
    <groupId>io.github.dailystruggle</groupId>
    <artifactId>RTP</artifactId>
    <version>INSERT_VERSION</version>
    <scope>provided</scope>
</dependency>
```

### Custom Events
* RandomSelectPlayerEvent
* RandomSelectQueueEvent
* LoadChunksPlayerEvent
* LoadChunksQueueEvent
* RandomPreTeleportEvent
* RandomTeleportEvent
* TeleportCancelEvent
* TeleportCommandSuccessEvent

### Getting a region by name
```
TeleportRegion teleportRegion = RTP.getRegion(String regionName)
```

### Doing stuff on event
In an event listener, reference any event getters and run code.
```
public final class OnRandomTeleport implements Listener {
    @EventHandler(priority = EventPriority.HIGHEST)
    public void onRandomTeleport(RandomTeleportEvent event) {
        if(configs.config.platformRadius>=0) {
            Bukkit.getScheduler().runTask(plugin, ()->makePlatform(event.getTo()));
        }
    }
}
```
Highest priority should make this run last, in case the location is modified by another listener.
Scheduling the task will make it run a bit later. In this case, I want to make a platform in the next gametick rather than right now.

and I register the listener normally
```
getServer().getPluginManager().registerEvents(new OnRandomTeleport(),this);
```