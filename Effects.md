### Intro
RTP includes async permissions parsing for fireworks, notes, particles, potions, and sounds.

Each effect is read from permissions, matching the format `rtp.effect.[event].[effect].[data]`

Parsing happens on command, pre-teleport, and teleport.

effect data can be cut off at any point, and the rest of the values will use defaults

For optimal use, skip permissions and implement effects in a plugin, applying preset effects on event.

### Firework
firework data has the following format: 

`type.number.power.color.fade.flicker.trail`

https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/FireworkEffect.Type.html
* type: what shape of firework, default=BALL
* number: how many fireworks, default=1
* power: how far to go before exploding, default=0
* color: hex ignition color, default=ffffff
* fade: hex fade color, default=ffffff
* flicker: whether to flicker, default=false
* trail: whether to have a trail, default=false

### Note
note data has the following format: 

`instrument.tone`

https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Instrument.html
* instrument: what instrument to use, default=PIANO
* tone: what tone to use, default=0


### Particle
particle data has the following format: 

`particle.number`

https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html
* particle: what particle to show, required
* number: how many particles, default=0

### Potion
potion data has the following format: 

`potionEffectType.duration.amplifier.ambient.particles.icon`

https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html
* potionEffectType: what potion effect to use, required
* duration: how long, in ticks, the potion should last, default=255
* amplifier: how strong the effect should be, default=1
* ambient: I don't know what this does, default=false
* particles: whether to show potion particles, default=false
* icon: whether to show potion icon, default=false

### Sound
sound data has the following format: 

`sound.volume.pitch`

There are 600+ sounds and tabcompletion has limits, so it isn't useful to register all of them as permissions at startup.

https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html
* sound: what sound use, required
* volume: how loud as a percentage, default=100
* pitch: pitch as a percentage, default=100
