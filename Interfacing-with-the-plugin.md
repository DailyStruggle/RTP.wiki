### As a Maven Dependency
to reference this code in a maven project, add the following to your pom.xml

```
<dependency>
    <groupId>io.github.dailystruggle</groupId>
    <artifactId>RTP</artifactId>
    <version>1.3.0</version>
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

### Getting a region by name
```
TeleportRegion teleportRegion = RTP.getRegion(String regionName)
```