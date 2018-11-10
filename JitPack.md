# JitPack

DependencyManager provides a `JitPackDependency` class with the following constructor:
```java
JitPackDependency(Plugin owner, GitHost gitHost, String user, String repository, String tag)
```

As an example, we'll be loading [Item-NBT-API](https://jitpack.io/#tr7zw/Item-NBT-API/).

`GitHost` is an enum that signifies where the source of the artifact is hosted, which is required by JitPack. The possible values are:

- `GitHost.GITHUB`
- `GitHost.BITBUCKET`
- `GitHost.GITLAB`
- `GitHost.GITEE`

We'll need to create a new instance of `JitPackDependency` and parse in the following parameters:

- `owner`: Instance of your Plugin
- `gitHost`: `Item-NBT-API` is hosted on [GitHub](https://github.com/tr7zw/Item-NBT-API), so we'll pass `GitHost.GITHUB`
- `user`: The GitHub username of the user that owns the repository (`tr7zw`)
- `repository`: The GitHub repository in which the artifacts are hosted (`Item-NBT-API`)
- `tag`: You can provide the tag of the GitHub release here, or a commit hash, or `master-SNAPSHOT`

Here's the result:
```java
Dependency dependency = new JitPackDependency(this, "tr7zw", "Item-NBT-API", "master-SNAPSHOT");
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