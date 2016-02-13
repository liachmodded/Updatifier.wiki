Adding Updatifier as a Maven/Gradle Dependency

Updatifier uses JitPack to allow you to add Updatifier as a Maven/Gradle dependency. To get started you need to add JitPack as a repository in your pom.xml:

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>
```

For gradle:

```gradle
maven {
    name = 'jitpack.io'
    url = 'https://jitpack.io'
}
```

Next you will want to add Updatifer as a dependency:

In `pom.xml`:

```xml
<dependency>
    <groupId>com.github.Flibio</groupId>
    <artifactId>Updatifier</artifactId>
    <version>RELEASE</version>
    <classifier>api</classifier>
</dependency>
```

In `build.gradle`:

```gradle
configurations {
  shade
  compile.extendsFrom shade
}

dependencies {
  shade 'com.github.Flibio:Updatifier:RELEASE:api'
}

jar {
  configurations.shade.copyRecursive().setTransitive(false).each { artifact ->
    from (zipTree(artifact))
  }
}
```