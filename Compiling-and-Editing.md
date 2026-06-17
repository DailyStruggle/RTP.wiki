This page covers building the RTP plugin from source.

For writing addons it is easier to depend on RTP via a build tool (see the [API](https://github.com/DailyStruggle/RTP/wiki/API) page) than to clone and build the whole repository.

### Prerequisites
* Git
* JDK 21 or newer (required - see the build scripts)
* A JVM-friendly IDE such as IntelliJ IDEA (optional but recommended)

The repository uses the Gradle wrapper, so you do **not** need a system-wide Gradle install.

### Getting the code
```
git clone https://github.com/DailyStruggle/RTP.git
cd RTP
```

### Building
RTP is a multi-module Gradle project (core, api, plugin, and the per-platform adapters under `platforms/`). Build everything with the wrapper:

```
./gradlew build          # Linux/macOS
gradlew.bat build        # Windows
```

The assembled plugin/mod jars are written to each module's `build/libs/` directory (for the Bukkit-family jar, `rtp-plugin/build/libs/`).

To build a single module or run a subset of tests:

```
./gradlew :rtp-plugin:build
./gradlew :rtp-core:test
./gradlew :rtp-plugin:test --tests "*LocaleParityTest*"
```

### Opening in IntelliJ
Open the `RTP` folder as a project; IntelliJ will detect the Gradle build and import all modules automatically. Use the Gradle tool window (or the run configurations) to build and test.

> Note: this is an open development tree. See [`CONTRIBUTING.md`](https://github.com/DailyStruggle/RTP/blob/V3/CONTRIBUTING.md) and the docs under [`docs/dev/`](https://github.com/DailyStruggle/RTP/tree/V3/docs/dev) before submitting changes.
