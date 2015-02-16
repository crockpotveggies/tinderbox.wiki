# Building on Mac OSX

Getting a couple common questions about building and running the app on OSX. Here's a brief summary on how to get up and running.

1. Download latest Java JDK http://www.oracle.com/technetwork/java/javaseproducts/downloads/index.html (note don't download the JRE, but the JDK)
2. Download SBT. This can be done in a couple ways, either through SBT website http://www.scala-sbt.org/ or download SBT via Homebrew by invoking **brew install sbt** in Terminal. Tinderbox uses an older version of SBT `0.13.2`.
3. Once you have these two programs downloaded, you can boot up SBT to run the source code via Terminal. From the project directory root type **sbt run**. If you want to use incremental compiling, then type **sbt ~run**.

If you still have issues running the app, please add a comment at this issue: https://github.com/crockpotveggies/tinderbox/issues/1

## Creating a "dist"

By typing **sbt dist** you will create a fully-packaged version of the app. The package will appear in `target/universal/tinderbox-1.1-SNAPSHOT.zip` (replace `1.1` with the current version). The OSX .app launcher needs the contents of the package to be unzipped to the project root so the structure looks like this:

- project root
-- dist
--- bin
--- conf
--- lib
--- README.md
--- share

Note that the unzipped package is re-named to `dist`.

## A note for Windows

It's been a while since I've worked with Windows so I don't have any support for that just yet. However, if you want to give it a try most issues you'll experience usually come down to SBT configs or issues with the JAVA_HOME variable.

## Heads up!

If this is the first time you're running the app, it may take up to 20 minutes to fetch dependencies. This is partly because StanfordNLP is a beast and is at least 130MB big. This is on top of all the other dependencies.