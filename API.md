## Gradle

  repositories {
    maven {
      url "https://lxgaming.github.io/repo/maven/"
    }
  }

  dependencies {
    provided "io.github.lxgaming:bungeeplayer:1.2.0" //Do not compile this into your plugin!
  }

## Usage

  BungeePlayer.getApi().getData();