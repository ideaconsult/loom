# Weaving the space (The Loom)

### Downloads and Maven artifacts

 https://nexus.ideaconsult.net/index.html#nexus-search;gav~net.ideaconsult~loom~~~
 
#### Development
##### [Ambit](https://github.com/ideaconsult/ambit) 4.1.0-SNAPSHOT dependency

The NanoWiki parser moved to [nmdataparser](https://github.com/enanomapper/nmdataparser).

````
<dependency>
  <groupId>net.ideaconsult</groupId>
  <artifactId>loom</artifactId>
  <version>3.0.0-SNAPSHOT</version>
</dependency>
````

### Build

Use JDK 11 and Maven to compile Java 8 bytecode. The build resolves AMBIT,
OpenTox and i5 snapshots from `nexus.ideaconsult.net`.

```sh
mvn -U clean verify -DskipTests=true
```

This packages the eight active modules and compiles their tests. CI skips test
execution because several tests need external services, local datasets or a
native Python installation.

### GitHub Actions and snapshots

Pull requests and pushes to `master` run Maven verification without
Nexus credentials. After an upstream snapshot changes, use **Actions → Maven CI →
Run workflow** on `master` to rebuild against Nexus. Leave **Publish snapshots**
unchecked for verification alone.

The `nexus-snapshots` environment must allow only the `master` branch. Set its
`NEXUS_USERNAME` and `NEXUS_PASSWORD` secrets to a snapshot publisher. The
`NEXUS_PUBLISH` repository variable controls uploads of `3.0.0-SNAPSHOT`.

- Unset or `disabled` permits verification only.
- `manual` allows publication through **Run workflow** with **Publish snapshots** checked.
- `automatic` also publishes successful pushes to `master`.

Publication rebuilds the verified revision on a fresh runner. Check Nexus before
retrying a failed deployment because some files may already have been uploaded.

### Releases

##### [Ambit](https://github.com/ideaconsult/ambit) 4.0.0 dependency
````
<dependency>
  <groupId>net.ideaconsult</groupId>
  <artifactId>loom</artifactId>
  <version>2.0.0-SNAPSHOT</version>
</dependency>
````

##### [Ambit](https://github.com/ideaconsult/ambit) 3.1.0 dependency
````
<dependency>
  <groupId>net.ideaconsult</groupId>
  <artifactId>loom</artifactId>
  <version>1.2.1</version>
</dependency>
````

##### [Ambit](https://github.com/ideaconsult/ambit) 3.0.2 dependency
````
<dependency>
  <groupId>net.ideaconsult</groupId>
  <artifactId>loom</artifactId>
  <version>1.1.2</version>
</dependency>
````

##### [Ambit](https://github.com/ideaconsult/ambit) 3.0.1 dependency
````
<dependency>
  <groupId>net.ideaconsult</groupId>
  <artifactId>loom</artifactId>
  <version>1.1.1</version>
</dependency>
````

##### [Ambit](https://github.com/ideaconsult/ambit) 2.7.x dependency
````
<dependency>
  <groupId>net.ideaconsult</groupId>
  <artifactId>loom</artifactId>
  <version>1.0.10</version>
</dependency>
````
