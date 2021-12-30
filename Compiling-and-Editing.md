This page includes instructions for downloading and modifying the RTP plugin core.

For making addons, it's easiest to reference RTP via maven rather than downloading this repository manually.

### Prerequisites
* computer
* internet connection
* git or github desktop
* Intellij IDEA
* Java 16
* vm flag --illegal-access=permit

### Downloading the code
I use github desktop for this, but git CLI (command line interface / bash / etc.) also works.

just copy the address or use the hyperlink to auto-open it in github desktop

![clone this](https://imgur.com/9VrW9lq.png)

`git clone []`

### setting a vm flag in intellij
For currently unknown reasons, class access in dependencies is weird. A vm flag can be set in intellij's maven settings to allow illegal access. It's deprecated but it works for now.

![vm flag location](https://i.imgur.com/EARuHRn.png)

### Minecraft Development plugin
I use an intellij plugin for spigot/paper plugin templates. I doubt it's necessary right now, but having it would make your setup look the same as mine.

![](https://i.imgur.com/5M9krap.png)

### compiling
Assuming you already have the repository and intellij, open the RTP folder as an intellij project.

![](https://i.imgur.com/fzX3jT7.png)

![The project should look something like this](https://i.imgur.com/hVPvtw0.png)

There should be a maven interface/menu on the right. Open it and navigate to "package"

![](https://i.imgur.com/gRfHCWq.png)

double-click "package" and (after downloading all the dependencies) it should compile automatically

![](https://i.imgur.com/ALtRewd.png)

and save the output to a "target" folder

![](https://i.imgur.com/zfMSes4.png)

### Editing
todo: nuanced code organizational info