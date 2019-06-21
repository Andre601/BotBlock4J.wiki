[BotBlock4J]: https://github.com/Nathan-Webb/BotBlock4J
[Jitpack]: https://jitpack.io

[release]: https://github.com/Andre601/BotBlock4J/releases/latest
[commits]: https://github.com/Andre601/BotBlock4J/commits/master

Version 2 of BotBlock4J (Just called V2 from now on) is a complete rewrite of the [Original BotBlock4J][BotBlock4J] meaning it breaks a lot of stuff.  
This page covers those changes and explains how you can switch to the new ones.

## Changed download
V2 no longer uses Bintray for providing the API.  
Instead, it switched to [Jitpack].

### Version
The advantage of using jitpack is, that you can use the latest [Release version][release] or the [latest commit hash][commits] as version.  
Replace the below displayed `{version}` with either the latest release version or the latest commit hash.

### Gradle
When using Gradle make sure you now have this added:  
```gradle
repositories {
    maven { url = "https://jitpack.io" }
}

dependencies {
 compile group: 'com.github.andre601', name: 'BotBlock4J', version: '{version}'
}
```

### Maven
For Maven you need to have this setup:  
```xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependency>
  <groupId>com.github.andre601</groupId>
  <artifactId>BotBlock4J</artifactId>
  <version>{version}</version>
</dependency>
```

## Changed Path
V2 no longer used `com.nathanwebb.BotBlock4J` as the base path.  
Instead, you now have to use `com.andre601.botblock4j` as path.

**Example**: `com.nathanwebb.BotBlock4J.BotBlockAPI` becomes `com.andre601.botblock4j.BotBlockAPI`

## Removed Classes
A few of the classes were either removed or merged into another one for simplicity and easier management.

The following classes were removed:
- `BotBlockException`, `EmptyResponseException`, `FailedToSendException`  
Those classes got permanently removed because their usage was not really needed.
- `BlockAuth`  
Was removed and some methods added to `BotBlockAPI.Builder`

## Renamed Classes
Classes were renamed for different reasons
- `BotBlockRequests` -> `RequestHandler`
- `RateLimitedException` -> `RatelimitedException`

## Renamed methods
There are also a lot of renames of old methods.
- `setListAuthToken(String, String)` -> `addAuthToken(String, String)`
- `startSendingGuildCounts()` -> `startAutoPost(BotBlockAPI)`
- `stopSendingGuildCounts()` -> `stopAutoPost()`

## Changed functionality
Some methods now behave differently.

### Adding sites
Previously you did something like this to add sites to the wrapper:  
```java
BlockAuth auth = new BlockAuth();

auth.setListAuthToken("botsite1", "token1");
auth.setListAuthToken("botsite2", "token2");
```

This has be changed to now use `BotBlockAPI` as class and allows a lot more customization and also chaining of the methods.

**Example**:  
```java
BotBlockAPI api = new BotBlockAPI.Builder()
    .addAuthToken("botsite1", "token1")
    .addAuthToken("botsite2", "token2")
    .setJDA(JDA)
    .build();
```

As you can see does this method also use `setJDA(JDA)` (Or `setShardManager(ShardManager)` if you use a ShardManager instead).  
This is now a required method to use for the auto-post feature.  
If you don't want to provide an instance of JDA (or ShardManager) use `disableJDARequirement(true)` in the Builder. This however will deny you the access and use of `startAutoPost(BotBlockAPI)` since it requires either ShardManager or JDA to be set up.