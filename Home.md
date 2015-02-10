# Tinderbox Wiki

## Building on Mac OSX

Getting a couple common questions about building and running the app on OSX. Here's a brief summary on how to get up and running.

1. Download latest Java JDK http://www.oracle.com/technetwork/java/javaseproducts/downloads/index.html (note don't download the JRE, but the JDK)
2. Download SBT. This can be done in a couple ways, either through SBT website http://www.scala-sbt.org/ or download SBT via Homebrew by invoking **brew install sbt** in Terminal.
3. Once you have these two programs downloaded, you can either boot up the app by using the OSX .app launcher included with the repo or via terminal from the project directory root type **sbt run**.

### Heads up!

If this is the first time you're running the app, it may take up to 20 minutes to fetch dependencies. This is partly because StanfordNLP is a beast and is at least 130MB big. This is on top of all the other dependencies.