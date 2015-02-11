# Tinderbox Wiki

## Building on Mac OSX

Getting a couple common questions about building and running the app on OSX. Here's a brief summary on how to get up and running.

1. Download latest Java JDK http://www.oracle.com/technetwork/java/javaseproducts/downloads/index.html (note don't download the JRE, but the JDK)
2. Download SBT. This can be done in a couple ways, either through SBT website http://www.scala-sbt.org/ or download SBT via Homebrew by invoking **brew install sbt** in Terminal.
3. Once you have these two programs downloaded, you can either boot up the app by using the OSX .app launcher included with the repo or via terminal from the project directory root type **sbt run**.

If you still have issues running the app, please add a comment at this issue: https://github.com/crockpotveggies/tinderbox/issues/1

### A note for Windows

It's been a while since I've worked with Windows so I don't have any support for that just yet. However, if you want to give it a try most issues you'll experience usually come down to SBT configs or issues with the JAVA_HOME variable.

### Heads up!

If this is the first time you're running the app, it may take up to 20 minutes to fetch dependencies. This is partly because StanfordNLP is a beast and is at least 130MB big. This is on top of all the other dependencies.

## Common Errors

###java.lang.OutOfMemoryError: GC overhead limit exceeded
Sometimes the .sbt_config file isn't set when it is installed OR the defaults just aren't enough. There are two potential fixes:

1. (Mac OSX) Create a file at **~/.sbt_config** and paste the contents:
``` SBT_OPTS="-XX:+CMSClassUnloadingEnabled -XX:MaxPermSize=2G -Xmx2048M" ```
2. Start up SBT using the command **sbt -mem 2048 run** (thanks to @damianpoole).

###Errors trying to log in
![SBT Error](https://pbs.twimg.com/media/B9hXCzGIMAAKjq4.png)
![Login Error](https://pbs.twimg.com/media/B9hXCBJIcAItsnu.png)

The two images above are very common if there's an issue when you're trying to login. This is almost always caused by a mismatch in the Java version being used to run the app. Tinderbox is built and runs using Java 7, and most often other computers will try to run Java 6 or 8. You can fix this by downloading the appropriate Java JDK version.

###java.io.IOError: java.io.EOFException
When using the bot you will get a stack trace that looks like this:

```
[ERROR] [02/10/2015 10:19:18.195] [application-akka.actor.default-dispatcher-5] [LocalActorRefProvider(akka://application)] guardian failed, shutting down system
java.io.IOError: java.io.EOFException
    at org.mapdb.Volume$FileChannelVol.getByte(Volume.java:860)
    at org.mapdb.Volume.getUnsignedShort(Volume.java:91)
    at org.mapdb.StoreWAL.longStackGetPage(StoreWAL.java:1077)
    at [LOTS MORE STACK TRACE]
```

This is caused by a bug in the internal database known as MapDB. Unfortunately, there is no quick fix for this, and it may be something you'll have to live with until a better DB or updated DB can be placed into the code.

If you experience this error, please leave a comment at https://github.com/crockpotveggies/tinderbox/issues/2