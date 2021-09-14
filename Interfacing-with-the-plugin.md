to reference this code in a maven project, add the following to your pom.xml

```
<dependency>
    <groupId>io.github.dailystruggle</groupId>
    <artifactId>RTP</artifactId>
    <version>1.3.0</version>
    <scope>provided</scope>
</dependency>
```

You can reference these custom events:
* RandomSelectPlayerEvent
* RandomSelectQueueEvent
* LoadChunksPlayerEvent
* LoadChunksQueueEvent
* RandomPreTeleportEvent
* RandomTeleportEvent
* TeleportCancelEvent

note: 'RandomSelectEvent' and 'LoadChunksEvent' may be called from a queue task

and to get a TeleportRegion by name, you can use 
```
TeleportRegion teleportRegion = RTP.getRegion(String regionName)
```