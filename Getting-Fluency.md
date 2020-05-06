Getting SpigotMenus into your project is easy. We use Gradle internally, but Maven or any other dependency manager can be used.

## Gradle Setup
Add this to your build.gradle

```groovy
repositories {
    maven { url 'https://repo.bristermitten.me/repository/maven-public/' }
}
```

```groovy
dependencies {
	implementation 'me.bristermitten:fluency:+' // (or a specific version)
}
```

## Maven Setup
```xml
	<repositories>
		<repository>
		    <id>bristermitten-repo</id>
		    <url>https://repo.bristermitten.me/repository/maven-public/</url>
		</repository>
	</repositories>
```
```xml
	<dependency>
	    <groupId>me.bristermitten</groupId>
	    <artifactId>fluency</artifactId>
	    <version>LATEST</version> <!-- or a specific version -->
	</dependency>
```

This will download the absolute latest version and add it to the classpath. To download release versions only, use the repository URL https://repo.bristermitten.me/repository/maven-releases/


You will also need to shade Fluency into your jar. This can be done with [Shadow](https://imperceptiblethoughts.com/shadow/) for Gradle or the [Maven Shade Plugin](https://maven.apache.org/plugins/maven-shade-plugin/) for Maven.
It is advised that you relocate Fluency to avoid potential version conflicts.

And you're done! You can now begin using Fluency.