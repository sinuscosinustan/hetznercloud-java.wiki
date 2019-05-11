To initialize the integration into your project, you'll have to import the dependency with Maven or Gradle.

### Maven

Repository:

Dependency:

```xml
<dependencies>
    <dependency>
        <groupId>me.tomsdevsn</groupId>
        <artifactId>hetznercloud-api</artifactId>
        <version>2.6.1</version>
        <scope>compile</scope>
    </dependency>
</dependencies>
```

### Gradle

You have to edit the `build.gradle`

```
repositories({
    mavenCentral()
})

dependencies({
    compile "me.tomsdevsn:hetznercloud-api:2.6.1"
})
```

### Getting started in your project

To use the integration, you'll have to initialize an instance.

Create an instance in your Main/Bootstrap class and initialize it.
```Java
  private static HetznerCloudAPI cloudAPI;
  
  private static void initializeCloudAPI(String token) {
    if (token == null) System.exit(1);
    cloudAPI = new HetznerCloudAPI(token);
  }
```