# Nexus (Maven Central, Sonatype, etc)

DependencyManager provides classes for Maven Central and various other Sonatype repositories that use the Nexus system:

- `MavenCentralDependency`
- `SonatypeOSSStagingDependency`
- `SonatypeOSSReleasesDependency`
- `SonatypeOSSSnapshotDependency`

All of these classes have the same constructor:
```java
MavenCentralDependency(Plugin owner, String group, String artifact, String version)
```

Create an instance of the class that you want, and pass in:

- The instance of your plugin
- The artifact's group ID
- The artifact's artifact ID
- The artifact's version

As an example, we'll load [Toml4J from Maven Central](https://mvnrepository.com/artifact/com.moandjiezana.toml/toml4j/0.7.2).

Here's the result:
```java
Dependency dependency = new MavenCentralDependency(this, "com.moandjiezana.toml", "toml4j", "0.7.2");
```

After we have created our Dependency instance, we can load it like normal by using `Dependency#load`:
```java
dependency.load(() -> { // On complete  
  System.out.println("Artifact has been loaded");  
}, (ex) -> { // On error  
  ex.printStackTrace();  
});
```

Or as a one-liner:
```java
dependency.load(this::start, Throwable::printStackTrace);```