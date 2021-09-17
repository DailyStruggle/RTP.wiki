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

### how I create a platform under the player using RandomTeleportEvent
In an event listener, I schedule a function to run in the next gametick, using the target location given by the event
```
public final class OnRandomTeleport implements Listener {
    @EventHandler(priority = EventPriority.HIGHEST) //highest priority should make this run last, in case of modified location
    public void onRandomTeleport(RandomTeleportEvent event) {
        if(configs.config.platformRadius>=0) {
            Bukkit.getScheduler().runTask(plugin, ()->makePlatform(event.getTo()));
        }
    }
}
```

and I register the listener normally
```
getServer().getPluginManager().registerEvents(new OnRandomTeleport(),this);
```