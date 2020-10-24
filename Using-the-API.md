# Maven

![Maven Central](https://img.shields.io/maven-central/v/ru.divinecraft/custom-stuff)

CustomStuff uses Maven as its build system and releases its binaries to Maven Central repository which allows you to easily depend on it in your projects.

## Depending on the API

In order to depend on CustomStuff API simply add the following to your `pom.xml`'s `dependencies` section:

```xml
<dependency>
    <groupId>ru.divinecraft</groupId>
    <artifactId>custom-stuff-api</artifactId>
    <version>${version.custom-stuff}</version>
    <scope>provided</scope>
</dependency>
```

where `${version.custom-stuff}` is the latest version of the API. Note that `provided` is the preferred scope of the dependency as the API classes should be provided at runtime by the implementation rather than the user of the API.

## Implementing the API

When implementing the API you can use CustomStuff as the parent of your artifact(s) although it is not required:

```xml
<parent>
    <groupId>ru.divinecraft</groupId>
    <artifactId>custom-stuff</artifactId>
    <version>${version.custom-stuff}</version>
</parent>
```

This will allow easier management of dependency and plugin versions as some of them are already specified in the parent module. You can also use `${project.parent.groupId}` and `${project.parent.version}` when referencing these of the CustomStuff API:
```xml
<parent>
    <groupId>${project.parent.groupId}</groupId>
    <artifactId>custom-stuff-api</artifactId>
    <version>${project.parent.version}</version>
</parent>
```

### Implementation requirements

In general, the implementation is free to use any libraries it requires, however there are the following requirements:

1. All API members (i.e. classes) should be provided at runtime by the API implementation
2. All dependencies of the API should be present at runtime