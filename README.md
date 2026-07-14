# jpms-maven-resolver-transport-file
The jpms-maven-resolver-transport-file repository is dedicated to making the [maven-resolver-transport-file](https://github.com/apache/maven-resolver) module compliant with the Java Platform Module System (JPMS). This compliance ensures that the maven-resolver-transport-file library can be seamlessly integrated into modular Java applications, leveraging the benefits of JPMS such as improved encapsulation, security, and maintainability.

## Features

* **JPMS Compliance:** The library is packaged as a JPMS module, enabling better encapsulation and dependency management in Java projects.
* **Ease of Use:** Simple integration into projects using JPMS.

## Getting Started
### Prerequisites

* **Java 11 or higher:** JPMS was introduced in Java 9, so a minimum of Java 11 is recommended for compatibility and support.
* **Maven or Gradle:** For dependency management and building the project.

Add the following dependency to your pom.xml:
```xml
<dependency>
    <groupId>dev.ikm.jpms</groupId>
	<artifactId>maven-resolver-transport-file</artifactId>
    <version>${latest-jpms-maven-resolver-transport-file-version}</version>
</dependency>
```

Add the following dependency to your build.gradle:
```groovy
implementation 'dev.ikm.jpms:maven-resolver-transport-file:${latest-jpms-maven-resolver-transport-file-version}'
```

In your module descriptor (module-info.java), declare the dependency on the jpms-maven-resolver-transport-file module:

```java
module your.module.name {
    requires dev.ikm.jpms.maven.resolver.transport.file;
}
```


## Issues and Contributions
Technical and non-technical issues can be reported to the [Issue Tracker](https://github.com/ikmdev/jpms-maven-resolver-transport-file/issues).

Contributions can be submitted via pull requests. Please check the [contribution guide](doc/how-to-contribute.md) for more details.
