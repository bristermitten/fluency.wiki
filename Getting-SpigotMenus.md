Getting SpigotMenus into your project is easy. We use Gradle, but Maven or any other dependency manager can be used.

## Gradle Setup
Add this to your build.gradle

```groovy
repositories {
    maven { url "https://jitpack.io" }
}
```

```groovy
dependencies {
	implementation 'com.github.knightzmc:fluency:aecd2b9098'
}
```

## Maven Setup
```xml
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```
```xml
	<dependency>
	    <groupId>com.github.knightzmc</groupId>
	    <artifactId>spigotmenus</artifactId>
	    <version>v1.0.1</version>
	</dependency>
```
Replace v1.0 with the latest [Release](https://github.com/knightzmc/spigotmenus/releases) or a commit tag

You can then either shade the library in, or add SpigotMenus to your dependencies in plugin.yml and put a compiled Jar into your plugins directory. More details on this in
And there you go! You're ready to start using SpigotMenus.